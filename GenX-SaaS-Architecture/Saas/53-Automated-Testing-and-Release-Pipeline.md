# 53 Automated Testing and Release Pipeline

**GenxSolutions · Revision 9** · [Index](00-Architecture-Index.md) · [Previous](52-Financial-Test-Dataset.md) · [Test register](16-Shared-Acceptance-Architecture.md)

ස්වයංක්‍රීය පරීක්ෂණ සහ නිකුතු ක්‍රියාවලිය

**Owner** · Release engineering

## Pipeline gates

| Stage | Run and retain | Stop when |
|---|---|---|
| Pull request | Extract the YAML, JSON and SQL blocks, validate schemas, run the offline checks below, lint migration and generated-client differences | Missing dependency, invalid artifact, unreviewed breaking change or failure |
| Build | Unit tests, money and time boundaries, dependency and secret checks, component inventory and build provenance | Failed tests, unaccepted critical finding or unverified build |
| Disposable database | Clean migration and upgrade, transaction barriers on separate connections, tenant and product denials, recovery replay | Duplicate effect, orphaned key, stale write or isolation failure |
| Service integration | Adapter lifecycle, portal and staff permissions, provider simulator, signed delivery fixtures, golden financial dataset and rollback | Unexplained variance, duplicate debit, incompatible event or invalid authorization |
| Staging | Chapter 16 scenarios by scope, accessibility, chapter 35 load profile and chapter 31 failover | Missing evidence, unapproved exclusion, breached target or unresolved critical issue |
| Release | Same approved build digest, staged cohort, on-call sign-off, monitored rollout | Security or billing failure, excessive errors, latency or queue age |
| After release | Reconciliation, restore evidence, cost and control review | Pause expansion until findings are resolved |

Store scenario, fixture version, expected and actual result, build and migration digest, reviewer, redacted evidence location, expiry and follow-up. Scope exclusions require a reviewer and reason. Do not report unexecuted cases as successful.

## Offline contract checks

Use Python 3 with PyYAML and jsonschema including date-time format support. From the folder containing the numbered Markdown files, extract the single Python fence below into a temporary CI script, keeping that folder as working directory. Run without Python optimization. This tests the documentation examples and in-memory reference constraints. It does not exercise HTTP services, the production database or a payment provider.

```python
import json, re, sqlite3, yaml
from pathlib import Path
from decimal import Decimal as D, ROUND_HALF_UP
from jsonschema import Draft202012Validator as Validator, FormatChecker

assert __debug__, "Enable assertions"
files = sorted(Path('.').glob('[0-9][0-9]-*.md'))
assert [int(f.name[:2]) for f in files] == list(range(54))
docs = [f.read_text(encoding='utf-8') for f in files]
def blocks(i, lang):
    return re.findall(r'^```' + lang + r'\n([\s\S]*?)^```', docs[i], re.M)
for f, text in zip(files, docs):
    assert f == files[0] or f.name in docs[0]
    for link in re.findall(r'\]\(([^)]+)\)', text):
        if not link.startswith(('https:', 'http:')):
            assert Path(link.split('#')[0]).exists(), link
ids = re.findall(r'^\| ((?:SA|GX|OP|B|C|E)\d\d|V\d\d[AB]|R[6789]\d\d) ', docs[16], re.M)
assert len(ids) == len(set(ids)) == 161
spec = yaml.safe_load(blocks(43, 'yaml')[0])
def expand(value):
    if isinstance(value, list):
        return [expand(v) for v in value]
    if not isinstance(value, dict):
        return value
    if '$ref' in value:
        target = spec
        for key in value['$ref'].split('/')[1:]:
            target = target[key]
        return expand(target)
    return {k: expand(v) for k, v in value.items()}
api = expand(spec)
schemas = api['components']['schemas']
for schema in schemas.values():
    Validator.check_schema(schema)
ops = {}
for path, methods in api['paths'].items():
    for method, op in methods.items():
        name = op['operationId']
        assert name not in ops and op['x-permission'] in docs[41], name
        ops[name] = op
        params = op['parameters']
        assert set(re.findall(r'{(\w+)}', path)) == {p['name'] for p in params if p['in']=='path'}
        if method == 'post':
            assert any(p['name']=='Idempotency-Key' and p['required'] for p in params)
def check(key, value, expected=True):
    schema = schemas[key] if isinstance(key, str) else key
    assert Validator(schema,format_checker=FormatChecker()).is_valid(value) == expected, (key,value)
examples = [json.loads(x) for x in blocks(43,'json')]
for obj, name in zip(examples, ['DraftOfferInput','CloseMonthlyPeriodInput','Accepted','Event','Terms','Terms'], strict=True):
    check(name,obj)
for obj, name in zip(blocks(44,'json'), ['AdapterCommand','AdapterResult'], strict=True):
    check(name,json.loads(obj))
e = examples[3]
check('Event',dict(e,payload={}),False)
h = dict(e,type='hold.changed',payload=dict(scope='PRODUCT',action='SET',holdId='h'))
check('Event',h,False)
check('Event',dict(h,productId='link',routeGeneration=1))
check('Event',dict(h,payload=dict(h['payload'],scope='TENANT')))
check('Hold',dict(h['payload'],expectedRevision=2,approvalId='a',reason='test'),False)
check('CloseMonthlyPeriodInput',dict(examples[1],fee=100),False)
check('Accepted',dict(examples[2],optionalMessage='new'))
check('Result',dict(id='x',state='DONE',revision=1,correlationId='c',newField=1))
check('Terms',dict(examples[4],items=[]),False)
check('Terms',dict(examples[4],items=[dict(examples[4]['items'][0],seats=1)]),False)
check('StartPaymentInput',dict(method='MANUAL',invoiceId='i',currency='LKR',amountMinor=10))
check('StartPaymentInput',dict(method='ONE_TIME',invoiceId='i',currency='LKR',amountMinor=10),False)
check('AutoDebit',dict(invoiceId='i',currency='LKR',amountMinor=10,expectedRevision=2),False)
check('Job',dict(jobId='j',initiatingOperation='RegisterCompany',revision=1,correlationId='c',state='SUCCEEDED'),False)
check('Job',dict(jobId='j',initiatingOperation='RegisterCompany',revision=2,correlationId='c',state='SUCCEEDED',resourceId='r'))
limit = next(p['schema'] for p in ops['ListInvoices']['parameters'] if p['name']=='limit')
assert limit['default']==25
for n in (0,1,100,101):
    check(limit,n,n in (1,100))
check('AutoDebit',dict(invoiceId='i',mandateId='m',currency='LKR',amountMinor=10,expectedRevision=1))
check('StartPaymentInput',dict(method='MANUAL',mandateId='m',invoiceId='i',currency='LKR',amountMinor=10),False)
draft=dict(lineId='l',sourceEventId='e',amountMinor=10,currency='LKR',kind='CREDIT',reason='correction',expectedRevision=1)
check('PrepareAdjustmentInput',draft)
check('PrepareAdjustmentInput',dict(draft,approvalId='a'),False)
check('ReviewAdjustmentInput',dict(decision='APPROVE',expectedRevision=1,reason='matched'))
check('PostAdjustmentInput',dict(expectedRevision=2),False)
check('PostAdjustmentInput',dict(expectedRevision=2,approvalId='a'))
check('Rule',dict(kind='ADDON',scope='COMPANY',code='support',effectiveAt='2027-04-01T00:00:00Z',enabled=True,currency='LKR',priceMinor=100000,term='MONTHLY',unit='company'))
check('Rule',dict(kind='DISCOUNT',scope='PRODUCT',code='TEN',productIds=['link'],effectiveAt='2027-04-01T00:00:00Z',enabled=True,policyRef='disc',percentBps=1000))
def valid_window(rule):
    from datetime import datetime
    return 'endsAt' not in rule or datetime.fromisoformat(rule['endsAt'].replace('Z','+00:00')) > datetime.fromisoformat(rule['effectiveAt'].replace('Z','+00:00'))
assert not valid_window(dict(examples[0]['rule'],endsAt='2027-03-01T00:00:00Z'))
assert ops['ExplainLine']['x-permission']=='case.billing.explain'
assert ops['ReadJobs']['x-permission']=='job.read'
assert ops['ReadOrderStatus']['x-permission']=='order.read'
assert 'invoiceId' not in schemas['Explanation']['properties']
assert {'reservedMinor','availableMinor','overdueMinor','unappliedMinor'} <= set(schemas['Balance']['properties'])
assert {'netMinor','taxMinor','nextRecurringMinor'} <= set(schemas['Preview']['properties'])
db = sqlite3.connect(':memory:')
db.executescript(blocks(46,'sql')[0])
def rejects(query):
    try:
        db.execute(query)
    except sqlite3.IntegrityError:
        return
    raise AssertionError(query)
db.executemany('INSERT INTO tenant VALUES(?)',[('A',),('B',)])
db.execute("INSERT INTO route VALUES('A',1,1)")
rejects("INSERT INTO route VALUES('A',2,1)")
rows = json.loads(blocks(52,'json')[0])
for i,row in enumerate(rows):
    key = tuple(row[k] for k in ('tenant','group','currency','period'))
    assert sum(row['lines']) == row['total']
    db.execute('INSERT INTO billing_group VALUES(?,?,?)',key[:3])
    for _ in range(4):
        db.execute('INSERT INTO run VALUES(?,?,?,?) ON CONFLICT DO NOTHING',key)
    db.execute('INSERT INTO posted VALUES(?,?,?,?,?,?)',(key[0],str(i),*key[1:],row['total']))
assert db.execute('SELECT count(*) FROM run').fetchone()==(4,)
assert dict(db.execute('SELECT ccy,sum(total) FROM posted GROUP BY ccy'))=={'LKR':2590000,'USD':2000}
rejects("INSERT INTO balance(tenant,invoice,collectible,reserved,exposure) VALUES('B','0',100,0,0)")
rejects("UPDATE posted SET total=1")
db.execute("INSERT INTO balance(tenant,invoice,collectible,reserved,exposure) VALUES('A','0',10000,0,0)")
claim = "UPDATE balance SET reserved=reserved+10000 WHERE tenant='A' AND invoice='0' AND unknown_count=0 AND collectible-reserved-exposure>=10000"
assert db.execute(claim).rowcount==1 and db.execute(claim).rowcount==0
db.execute("INSERT INTO request_log VALUES('portal','user','A','pay','k','first')")
rejects("INSERT INTO request_log VALUES('portal','user','A','pay','k','changed')")
q = lambda x: x.quantize(D('0.01'), rounding=ROUND_HALF_UP)
x = D('1.045')
assert q(x)+q(q(x)*D('0.10'))==D('1.16') and q(x*D('1.10'))==D('1.15')
assert D('13000')*D('.92')*D('.90')+1500==12264
assert 108000-3*9000==81000 and 12000+8000-300-200==19500
assert len(ops)==48 and len(schemas)==59
permissions = {a.strip() for r in docs[41].splitlines() if r.startswith('|') for a in r.split('|')[2].split(',')}
assert all(o['x-permission'] in permissions for o in ops.values())
cash = dict(providerAccount='p',settlementRef='s',amountMinor=1200,currency='LKR',approvalId='a')
check('ConfirmReceiptInput',cash,False)
check('ConfirmReceiptInput',dict(cash,groupId='G2'))
db.execute("INSERT INTO matched VALUES('p','s','A','G2','LKR')")
rejects("INSERT INTO matched VALUES('p','s','A','G1','LKR')")
rejects("INSERT INTO applied VALUES('p','s','A','G2','LKR','0')")
db.execute("INSERT INTO applied VALUES('p','s','A','G2','LKR','1')")
rejects("INSERT INTO run VALUES('A','G1','LKR','2027-13-01')")
rejects("INSERT INTO run VALUES('A','G1','LKR','2027-05-01x')")
db.execute("INSERT INTO run VALUES('A','G1','LKR','2027-05-01')")
rejects("INSERT INTO posted VALUES('A','bad','G1','LKR','2027-05-01',1.5)")
db.execute("UPDATE balance SET exposure=reserved,reserved=0,unknown_count=1 WHERE tenant='A' AND invoice='0'")
db.execute("UPDATE balance SET collectible=7000 WHERE tenant='A' AND invoice='0'")
available = "SELECT available FROM electronic WHERE tenant='A' AND invoice='0'"
assert db.execute(available).fetchone()==(0,) and db.execute(claim).rowcount==0
rejects("UPDATE balance SET reserved=1 WHERE tenant='A' AND invoice='0'")
db.execute("SAVEPOINT failure")
db.execute("UPDATE balance SET exposure=0,unknown_count=0 WHERE tenant='A' AND invoice='0'")
assert db.execute(available).fetchone()==(7000,)
db.execute("ROLLBACK TO failure")
assert db.execute(available).fetchone()==(0,)
settle = "UPDATE balance SET exposure=0, unknown_count=0, collectible=0 WHERE tenant='A' AND invoice='0' AND exposure=10000"
assert db.execute(settle).rowcount==1 and db.execute(settle).rowcount==0
db.execute("INSERT INTO correction_target VALUES('A','line',1,10000)")
post = "UPDATE correction_target SET reversible=reversible-7000,revision=revision+1 WHERE tenant='A' AND line='line' AND revision=1 AND reversible>=7000"
assert [db.execute(post).rowcount for _ in range(2)]==[1,0]
assert db.execute("SELECT reversible FROM correction_target").fetchone()==(3000,)
adapter = dict(operationId='op',routeGeneration=1,expectedRevision=1,correlationId='c')
for action in ('SUSPEND','PAUSE','REVOKE'):
    check('AdapterCommand',dict(adapter,action=action),action=='SUSPEND')
failed = dict(operationId='op',state='FAILED',revision=1,retryable=False,correlationId='c')
check('AdapterResult',failed,False)
check('AdapterResult',dict(failed,failureCode='STALE_REVISION'))
price = dict(kind='PRICE',scope='PRODUCT',code='monthly',productIds=['link'],effectiveAt='2027-04-01T00:00:00Z',enabled=True,currency='LKR',priceMinor=1000,term='MONTHLY')
check('Rule',price,False)
check('Rule',dict(price,planIds=['basic']))
policy = dict(catalogueId='c',expectedRevision=1,code='private')
check('DraftPolicyInput',dict(policy,settings=dict(agreementId='a')),False)
check('DraftPolicyInput',dict(policy,settings=dict(agreementId='a',groupId='G1')))
check('CreateCatalogueInput',dict(expectedLiveRevision=0,reason='initial'))
check('RollbackPublicationInput',dict(targetCatalogueId='a',approvalId='ok',expectedLiveRevision=2,reason='review'))
check('CaptureConsentInput',dict(groupId='G1',purpose='OFFER',targetId='q',termsVersion='1',evidenceRef='proof'))
check('ResolveUsageInput',dict(productId='link',reservationId='r',outcome='FAILED',evidenceRef='proof',expectedRevision=1))
snap = dict(productId='link',scopeId='storage',source='s',eventKey='e',localDay='2027-05-01',meterVersion=1,unit='GB_DAY',units='2.5',evidenceRef='proof')
check('RecordSnapshotInput',snap)
check('RecordSnapshotInput',dict(snap,unit='terminal_day'),False)
check('RecordSnapshotInput',dict(snap,units='0'))
check('OrderStatus',dict(orderId='o',state='SCHEDULED',asOf='2027-05-01T00:00:00Z'),False)
statement = dict(id='s',groupId='G1',period='2027-05-01',currency='LKR',totalMinor=0,issuedAt='2027-06-01T00:00:00Z',lines=[],policyIds=['p'])
check('ZeroStatement',statement)
check('ZeroStatement',dict(statement,totalMinor=1),False)
assert [5*rate+200 for rate in (1000,1500,900)]==[5200,7700,4700]
assert (D('2.0')-D('2.5'))*100==-50
# F3 fixture. Two groups share tenant, currency, time, product and catalogue.
from itertools import product
def preview_key(group, seats, term, coupon):
    if group not in grants:
        raise PermissionError(group)
    inputs = dict(tenant='A', groupId=group, productId='link', currency='LKR',
                  effectiveAt='2027-05-01T00:00:00Z', catalogue=3, planId='base',
                  seats=seats, term=term, coupon=coupon)
    return json.dumps(inputs,sort_keys=True)
grants = {'G1','G2'}
keys = {preview_key(*args) for args in product(grants,(5,50),('MONTHLY','ANNUAL'),('','TEN'))}
assert len(keys)==16
grants.remove('G2')
try:
    preview_key('G2',5,'MONTHLY','')
except PermissionError:
    pass
else:
    raise AssertionError('revoked preview')
# Revision 9 regressions
assert spec['info']['version']=='3.1.0'
assert set(schemas['Job']['properties']['initiatingOperation']['enum']) == {k for k,v in ops.items() if '202' in v['responses']}
assert ops['IssueEnrollmentInvite']['security']==[{'workload':[]}]
assert ops['IssueEnrollmentInvite']['x-permission']=='enrollment.invite'
assert ops['AppointPayer']['x-permission']==ops['RevokePayer']['x-permission']=='billing.delegate'
invite = dict(initialRole='OWNER',routeGeneration=1,expectedRevision=1)
check('IssueEnrollmentInviteInput',invite)
check('IssueEnrollmentInviteInput',dict(invite,initialRole='MEMBER'),False)
check('IssueEnrollmentInviteInput',dict(invite,recipient='other'),False)
for role in ('OWNER','ADMIN')*2:
    db.execute("INSERT INTO initial_slot VALUES('A','e',?) ON CONFLICT DO NOTHING",(role,))
assert db.execute('SELECT count(*) FROM initial_slot').fetchone()==(2,)
rejects("INSERT INTO initial_slot VALUES('A','e','MEMBER')")
payer = dict(principalId='p',verificationRef='v',role='BILLING_ADMIN',ceilingMinor=5000,currency='LKR',expiresAt='2028-01-01T00:00:00Z',expectedRevision=1)
check('AppointPayerInput',payer)
check('AppointPayerInput',dict(payer,role='BILLING_VIEWER'),False)
check('RevokePayerInput',dict(reason='replaced',expectedRevision=1))
db.execute("INSERT INTO appointment VALUES('A','G1','LKR','o','p')")
rejects("INSERT INTO appointment VALUES('A','G1','LKR','o','o')")
rejects("INSERT INTO appointment VALUES('B','G1','LKR','o','p')")
# FX19 and FX20, independent of the previous April fixture
db.execute("UPDATE balance SET collectible=10000,exposure=3000,unknown_count=1 WHERE tenant='A' AND invoice='0'")
assert db.execute(available).fetchone()==(0,)
rejects("UPDATE balance SET reserved=7000 WHERE tenant='A' AND invoice='0'")
db.execute("SAVEPOINT partial")
db.execute("UPDATE balance SET exposure=0,unknown_count=0 WHERE tenant='A' AND invoice='0'")
assert db.execute(available).fetchone()==(10000,)
db.execute('ROLLBACK TO partial')
success = "UPDATE balance SET exposure=0,unknown_count=0,collectible=collectible-3000 WHERE tenant='A' AND invoice='0' AND unknown_count=1"
assert [db.execute(success).rowcount for _ in range(2)]==[1,0]
assert db.execute(available).fetchone()==(7000,)
db.execute("UPDATE balance SET unknown_count=2,exposure=3000 WHERE tenant='A' AND invoice='0'")
db.execute("UPDATE balance SET unknown_count=1,exposure=1000 WHERE tenant='A' AND invoice='0'")
assert db.execute(available).fetchone()==(0,)
settings = dict(reminderOffsets=[3,1],extensionLimit=1,trialSeatCap=5,expiryAction='SUMMARY',proration='NEXT_CYCLE',taxPolicyId='tax-1',rounding='NET_FIRST')
check('DraftPolicyInput',dict(policy,settings=settings))
check('PolicyView',dict(id='v1',catalogueId='c',code='offer',revision=2,settings=settings))
for bad in [dict(reminderOffsets=[1,1]),dict(extensionLimit=-1),dict(proration='FREE'),dict(rounding='NET_FIRST'),dict(taxPolicyId='tax-1')]:
    check('DraftPolicyInput',dict(policy,settings=bad),False)
base = dict(id='i',sourceKey='src',netMinor=10000,taxMinor=0,grossMinor=10000,kind='PRODUCT_SEAT',label='Seat')
check('Line',base)
check('PostedLine',base,False)
invoice = {k:0 for k in schemas['Invoice']['required']}
invoice.update(id='inv',currency='LKR',lines=[dict(base,balanceRevision=1)],state='ISSUED',groupId='G1',asOf='2027-06-01T00:00:00Z',dueDate='2027-06-30',netMinor=10000,totalMinor=10000,outstandingMinor=10000,collectibleMinor=10000,exposureMinor=3000,collectionBlock='UNKNOWN_ATTEMPT')
for valid,entry in [(True,invoice),(False,dict(invoice,lines=[base])),(False,dict(invoice,availableMinor=7000))]:
    check('Invoice',entry,valid)
    check('Page',dict(items=[entry],nextCursor=None),valid)
closed = dict(jobId='j',initiatingOperation='CloseMonthlyPeriod',state='SUCCEEDED',revision=2,correlationId='c',resourceId='res')
check('Job',closed,False)
for kind in ('INVOICE','ZERO_STATEMENT'):
    check('Job',dict(closed,resultKind=kind))
check('Job',dict(closed,initiatingOperation='RegisterCompany',resultKind='INVOICE'),False)
check('Job',dict(closed,initiatingOperation='RegisterCompany'))
check('Job',dict(jobId='j',initiatingOperation='CloseMonthlyPeriod',state='PENDING',revision=1,correlationId='c'))
for key in ('R812a','R812b'):
    assert key in docs[16] and key in docs[46] and key in docs[53]
# Service decisions that go beyond structural schema validation
def offer_valid(settings, trial_days, approved_method):
    return (all(0 < n < trial_days for n in settings['reminderOffsets'])
            and settings['rounding']==approved_method)
assert offer_valid(settings,14,'NET_FIRST')
assert not offer_valid(dict(settings,reminderOffsets=[14]),14,'NET_FIRST')
assert not offer_valid(settings,14,'GROSS_FIRST')
assert all(x in docs[43] for x in ('IssueEnrollmentInvite','AppointPayer','RevokePayer','ReadDraftPolicy'))
assert 'order.prepare' not in docs[3]
assert 'Approved order, permitted product' not in docs[6]
assert 'R805' in next(r for r in docs[53].splitlines() if r.startswith('| G1 ·'))
def evidence_ready(gate, reviewed):
    required = {'R812a'} if gate=='G1' else {'R812a','R812b'}
    return required <= reviewed
assert not evidence_ready('G1',{'R812b'})
assert evidence_ready('G1',{'R812a'})
assert not evidence_ready('G2',{'R812a'})
assert evidence_ready('G2',{'R812a','R812b'})
# Final Revision 9 contract and fixture checks
for operation in ('StartPayment','AutoDebit'):
    responses = ops[operation]['responses']
    assert '202' in responses
    conflict = responses['409']['content']['application/json']
    check(conflict['schema'],conflict['example'])
    assert conflict['example']['code']=='UNKNOWN_ATTEMPT' and not conflict['example']['retryable']
    blocked = dict(jobId='queued-1',initiatingOperation=operation,state='FAILED',
                   errorCode='UNKNOWN_ATTEMPT',revision=2,correlationId='c')
    check('Job',blocked)
    check('Job',dict(blocked,resourceId='paid'),False)
check('StartPaymentInput',dict(method='MANUAL',invoiceId='i',amountMinor=10000,currency='LKR'))
for provider,bank_applied,excess in [(0,10000,0),(2000,8000,2000)]:
    receipts = {}
    for _ in range(2):
        receipts.setdefault(('account','settlement'),10000)
    cash = sum(receipts.values())
    applied = min(cash,10000-provider)
    assert (applied,cash-applied)==(bank_applied,excess)
    assert provider+applied==10000
# R901 reference transactions. Setup acceptance has no seat effect.
db.execute("CREATE TABLE setup_accept(token TEXT PRIMARY KEY, accepted_day TEXT NOT NULL)")
db.execute("CREATE TABLE activated(token TEXT PRIMARY KEY REFERENCES setup_accept(token), first_paid_day TEXT NOT NULL)")
for token,held,free in [('valid',True,False),('expired',False,True),('full',False,False)]:
    for _ in range(2):
        db.execute("INSERT INTO setup_accept VALUES(?, '2027-04-15') ON CONFLICT DO NOTHING",(token,))
    assert db.execute("SELECT count(*) FROM activated WHERE token=?",(token,)).fetchone()==(0,)
    for _ in range(2):
        db.execute("INSERT INTO activated SELECT token,'2027-05-01' FROM setup_accept WHERE token=? AND (? OR ?) ON CONFLICT DO NOTHING",(token,held,free))
assert db.execute("SELECT count(*) FROM setup_accept").fetchone()==(3,)
assert db.execute("SELECT token,first_paid_day FROM activated ORDER BY token").fetchall()==[('expired','2027-05-01'),('valid','2027-05-01')]
def migration_proof(clean, resumed, checksum, approved, reconciled):
    return clean==resumed=='M08' and bool(approved) and checksum==approved and reconciled
assert migration_proof('M08','M08','fixture','fixture',True)
assert not migration_proof('M08','M07','fixture','fixture',True)
assert not migration_proof('M08','M08','other','fixture',True)
assert not migration_proof('M08','M08','fixture','fixture',False)
assert db.execute('PRAGMA integrity_check').fetchone()==('ok',)
assert not db.execute('PRAGMA foreign_key_check').fetchall()
# Product example and monthly-close arithmetic. These are reference tests only.
from fractions import Fraction
def room_free(start, finish, confirmed):
    if start >= finish:
        raise ValueError('invalid interval')
    return not any(a < finish and start < b for a,b in confirmed)
assert room_free(600,660,[(540,600)])
assert not room_free(570,630,[(540,600)])
assert not room_free(510,660,[(540,600)])
try:
    room_free(600,600,[])
except ValueError:
    pass
else:
    raise AssertionError('zero duration')
eligible = [(day,person) for day in range(1,31) for person in ('a','b')]
eligible += [(day,'c') for day in range(16,31)] + [(16,'c')]
assert len(set(eligible)) == 75
assert Fraction(len(set(eligible))*3000,30)+600 == 8100
for view in ('mindmap','flowchart TD'):
    assert any(x.startswith(view) for x in blocks(1,'mermaid'))
assert any(x.startswith('sequenceDiagram') for x in blocks(42,'mermaid'))
for heading in ('Use-case diagram','activity diagram','sequence diagram','Data-flow diagram','decision logic'):
    assert heading in docs[44]

print('Offline checks passed',len(ops),'operations',len(schemas),'schemas')
```

Run disjoint tests with isolated fixtures. The in-memory SQL loop tests deterministic replays only. The real concurrency gate must use separate sessions and a synchronized start on the selected engine. A passing schema does not by itself establish a valid date range, authorization, current policy or deployment readiness.

## Release evidence for Revision 9

| Gate | Required evidence | Decision owner |
|---|---|---|
| G1 · Contract freeze | R801–R805, R811, R812a, R901–R906 and R907 contract check. Include permission denials, generated v3 clients, SQL reference tests and approval | Platform, finance and product leads |
| G2 · Paid pilot | R806–R810, R812b, R813 and R907 upgrade check. Repeat R805 and R901–R906 against services. Require two-month reconciliation, provider simulator and separate PostgreSQL connections | Product and finance leads |
| G3 · Production | R814, remaining applicable chapter 16 cases, load, restore, regional approvals and operational rollback record | Release operator and chapter 51 approvers |

Store the build ID, contract version, environment, measured values, expected result, redacted evidence, approver, date and exceptions for every gate. Any unexplained difference, duplicate effect, unauthorized scope or missed recovery target stops promotion. Offline checks cover schemas and reference behavior only. Mark service tests pending until evidence exists.

## Final release record

Attach independent R812a and R812b proof references to the same R812 scenario. Each carries environment, contract digest, build, migration version, run ID, reviewer, outcome and evidence location. Require R812a before G1 and both before G2. R812b must include clean and resumed upgrade runs ending at M08, approved target checksum, before and after balances and the chapter 46 invariant checks. M07 alone cannot pass. G3 inherits both gates. Reject missing, failed, expired or mismatched evidence. R907 exercises each omission. An offline run cannot sign off a gate.

From the numbered folder run the Python block above in a clean environment. Generate clients from the chapter 43 YAML and exercise tenant owner, payer, worker and staff paths against the same build. Run the one-product sequence before the second product and month. Stop release on an authorization leak, duplicate payment, ambiguous result, reconciliation difference or failed recovery target.
