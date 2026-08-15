# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

补纸台账的数字全是 0，但行是在的，帮我修掉。

库房要两张台账：一张按纸种汇总领用，一张按工序汇总领用。演示数据里只有一次领用记录：已完工的工单 TK-0003 在补纸这道工序上领了 12 张 P-MA-08 薄麻纸，薄麻纸每张 9 克。现在的表现：

1. GET /api/ledger/papers 的 items 里确实有 P-MA-08 这一行，name 也对（薄麻纸），但 draws、sheets、grams、tickets 四个字段全是 0；
2. 同一个响应的 totals 里 papers 是 1、tickets 是 1，这两个是对的，但 draws、sheets、grams 也全是 0；
3. GET /api/ledger/steps 一样：infill 那一行在、step_label 是「补纸」，draws 和 sheets 都是 0；
4. GET /api/ledger/shelves 里 P-MA-08 的 sheets 是 388（这个对，400 减 12），但 drawn 是 0；
5. GET /api/report/overview 的 sheets_drawn 是 0，应该是 12；sheets_left 是 1484，这个对；
6. 命令行一样：guji ledger 打出「P-MA-08 薄麻纸 领用 0 次 0 张 0 克 工单 0 张」，合计行是「领用 0 次，0 张，0 克，涉及 1 种纸、1 张工单」；guji papers 里 P-MA-08 的已领是 0 张；
7. GET /api/tickets/TK-0003/draws 完全正常，列出那一条领用：ticket_id TK-0003、step infill、paper_code P-MA-08、sheets 12。原始记录没问题，是汇总出来的数字不对；
8. 按工单过滤也一样：ledger -ticket TK-0001 正确地什么都不打（那张工单确实还没领纸），但 ledger -ticket TK-0003 的数字仍然全是 0；
9. 走工序会新产生领用记录，走完之后台账里对应的行会出现，但数字照样是 0。

复现：GET /api/ledger/papers，看 items[0] 的 draws / sheets / grams / tickets 四个字段。

期望行为：
- 按纸种的每一行要如实累加：领用次数、张数、克重（张数乘每张克重）、涉及的工单数；
- 演示数据下 P-MA-08 应该是 draws=1、sheets=12、grams=108、tickets=1；
- 同一种纸被多次领用时要累加成一行，克重按各次张数分别乘每张克重再相加；
- 同一种纸被多张工单领用时，tickets 是不同工单的个数，同一张工单领多次只算一个；
- 不同纸种之间互不串数；
- 按工序的每一行同理：领用次数与张数如实累加，行的顺序按六道工序的走序；
- totals 的 draws / sheets / grams 必须等于各行之和；
- 货架报表的 drawn 与总览的 sheets_drawn 必须和台账一致；
- 一条领用都没有的工单，台账是空的。

仓库里已有覆盖这个行为的测试。修完请保证 go test ./... 全绿。

## 含 Bug 版本

- 仓库：vance1028/guji-01
- 仓库地址：https://github.com/vance1028/guji-01.git
- parent SHA：a4ba8185a5fdd5da76e9f8e24237a4d5c436987f

## 复现步骤

```bash
git clone -- https://github.com/vance1028/guji-01.git bug-repro
cd bug-repro
git checkout --detach a4ba8185a5fdd5da76e9f8e24237a4d5c436987f
go test ./internal/ledger/ -run TestLedgerUsage -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/ledger/ -run TestLedgerUsage -count=1 -v
=== RUN   TestLedgerUsageCountsTheSeededDraw
    usage_behavior_test.go:29: Draws = 0, want 1: one draw is on the books
    usage_behavior_test.go:32: Sheets = 0, want 12
    usage_behavior_test.go:35: Grams = 0, want 108: twelve sheets of nine grams
    usage_behavior_test.go:38: Tickets = 0, want 1
--- FAIL: TestLedgerUsageCountsTheSeededDraw (0.00s)
=== RUN   TestLedgerUsageIsNotZero
    usage_behavior_test.go:46: P-MA-08: the ledger counted no draws even though it has a line
    usage_behavior_test.go:49: P-MA-08: the ledger counted no sheets
    usage_behavior_test.go:52: P-MA-08: the ledger counted no weight
    usage_behavior_test.go:55: P-MA-08: the ledger counted no tickets
--- FAIL: TestLedgerUsageIsNotZero (0.00s)
=== RUN   TestLedgerUsageAddsSeveralDrawsOfOnePaperUp
    usage_behavior_test.go:79: Draws = 0, want 4
    usage_behavior_test.go:82: Sheets = 0, want 24: 12 + 5 + 3 + 4
    usage_behavior_test.go:85: Grams = 0, want 216: 24 sheets of nine grams
    usage_behavior_test.go:88: Tickets = 0, want 3
--- FAIL: TestLedgerUsageAddsSeveralDrawsOfOnePaperUp (0.00s)
=== RUN   TestLedgerUsageKeepsThePapersApart
    usage_behavior_test.go:121: P-MA-08 = draws 0 sheets 0 grams 0, want 1/12/108
    usage_behavior_test.go:121: P-MA-12 = draws 0 sheets 0 grams 0, want 1/10/120
    usage_behavior_test.go:121: P-PI-14 = draws 0 sheets 0 grams 0, want 1/18/252
--- FAIL: TestLedgerUsageKeepsThePapersApart (0.00s)
=== RUN   TestLedgerUsagePerStepCountsTheDraws
    usage_behavior_test.go:159: infill: Draws = 0, want 2
    usage_behavior_test.go:162: infill: Sheets = 0, want 22
    usage_behavior_test.go:159: bind: Draws = 0, want 1
    usage_behavior_test.go:162: bind: Sheets = 0, want 2
--- FAIL: TestLedgerUsagePerStepCountsTheDraws (0.00s)
=== RUN   TestLedgerUsageTotalsAgreeWithTheLines
    usage_behavior_test.go:191: Sum = {Draws:0 Sheets:0 Grams:0 Papers:3 Tickets:3}, want 3 draws, 40 sheets, 480 grams
--- FAIL: TestLedgerUsageTotalsAgreeWithTheLines (0.00s)
=== RUN   TestLedgerUsageAgreesWithTheShelfReport
--- PASS: TestLedgerUsageAgreesWithTheShelfReport (0.00s)
=== RUN   TestLedgerUsageOfOneTicketOnly
    usage_behavior_test.go:227: the line = {PaperCode:P-MA-12 Name:中麻纸 Draws:0 Sheets:0 Grams:0 Tickets:0}
--- FAIL: TestLedgerUsageOfOneTicketOnly (0.00s)
=== RUN   TestLedgerUsageAfterAWholeRunOfDraws
    usage_behavior_test.go:254: Draws = 0, want 6
    usage_behavior_test.go:258: Sheets = 0, want 21
    usage_behavior_test.go:261: Grams = 0, want 231
    usage_behavior_test.go:270: survey: Draws = 0, want 1
    usage_behavior_test.go:273: survey: Sheets = 0, want 1
    usage_behavior_test.go:270: clean: Draws = 0, want 1
    usage_behavior_test.go:273: clean: Sheets = 0, want 2
    usage_behavior_test.go:270: deacid: Draws = 0, want 1
    usage_behavior_test.go:273: deacid: Sheets = 0, want 3
    usage_behavior_test.go:270: infill: Draws = 0, want 1
    usage_behavior_test.go:273: infill: Sheets = 0, want 4
    usage_behavior_test.go:270: flatten: Draws = 0, want 1
    usage_behavior_test.go:273: flatten: Sheets = 0, want 5
    usage_behavior_test.go:270: bind: Draws = 0, want 1
    usage_behavior_test.go:273: bind: Sheets = 0, want 6
--- FAIL: TestLedgerUsageAfterAWholeRunOfDraws (0.00s)
=== RUN   TestLedgerUsageIsStableAcrossReads
--- PASS: TestLedgerUsageIsStableAcrossReads (0.00s)
=== RUN   TestLedgerUsageOfAnEmptyStore
--- PASS: TestLedgerUsageOfAnEmptyStore (0.00s)
FAIL
FAIL	guji/internal/ledger	0.002s
FAIL

```

stderr：

```text
warning: internal/ledger/usage_behavior_test.go has type 100755, expected 100644
warning: internal/ledger/usage_behavior_test.go has type 100755, expected 100644

```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/ledger/ -run TestLedgerUsage -count=1 -v
=== RUN   TestLedgerUsageCountsTheSeededDraw
    usage_behavior_test.go:29: Draws = 0, want 1: one draw is on the books
    usage_behavior_test.go:32: Sheets = 0, want 12
    usage_behavior_test.go:35: Grams = 0, want 108: twelve sheets of nine grams
    usage_behavior_test.go:38: Tickets = 0, want 1
--- FAIL: TestLedgerUsageCountsTheSeededDraw (0.01s)
=== RUN   TestLedgerUsageIsNotZero
    usage_behavior_test.go:46: P-MA-08: the ledger counted no draws even though it has a line
    usage_behavior_test.go:49: P-MA-08: the ledger counted no sheets
    usage_behavior_test.go:52: P-MA-08: the ledger counted no weight
    usage_behavior_test.go:55: P-MA-08: the ledger counted no tickets
--- FAIL: TestLedgerUsageIsNotZero (0.00s)
=== RUN   TestLedgerUsageAddsSeveralDrawsOfOnePaperUp
    usage_behavior_test.go:79: Draws = 0, want 4
    usage_behavior_test.go:82: Sheets = 0, want 24: 12 + 5 + 3 + 4
    usage_behavior_test.go:85: Grams = 0, want 216: 24 sheets of nine grams
    usage_behavior_test.go:88: Tickets = 0, want 3
--- FAIL: TestLedgerUsageAddsSeveralDrawsOfOnePaperUp (0.00s)
=== RUN   TestLedgerUsageKeepsThePapersApart
    usage_behavior_test.go:121: P-MA-08 = draws 0 sheets 0 grams 0, want 1/12/108
    usage_behavior_test.go:121: P-MA-12 = draws 0 sheets 0 grams 0, want 1/10/120
    usage_behavior_test.go:121: P-PI-14 = draws 0 sheets 0 grams 0, want 1/18/252
--- FAIL: TestLedgerUsageKeepsThePapersApart (0.00s)
=== RUN   TestLedgerUsagePerStepCountsTheDraws
    usage_behavior_test.go:159: infill: Draws = 0, want 2
    usage_behavior_test.go:162: infill: Sheets = 0, want 22
    usage_behavior_test.go:159: bind: Draws = 0, want 1
    usage_behavior_test.go:162: bind: Sheets = 0, want 2
--- FAIL: TestLedgerUsagePerStepCountsTheDraws (0.00s)
=== RUN   TestLedgerUsageTotalsAgreeWithTheLines
    usage_behavior_test.go:191: Sum = {Draws:0 Sheets:0 Grams:0 Papers:3 Tickets:3}, want 3 draws, 40 sheets, 480 grams
--- FAIL: TestLedgerUsageTotalsAgreeWithTheLines (0.00s)
=== RUN   TestLedgerUsageAgreesWithTheShelfReport
--- PASS: TestLedgerUsageAgreesWithTheShelfReport (0.00s)
=== RUN   TestLedgerUsageOfOneTicketOnly
    usage_behavior_test.go:227: the line = {PaperCode:P-MA-12 Name:中麻纸 Draws:0 Sheets:0 Grams:0 Tickets:0}
--- FAIL: TestLedgerUsageOfOneTicketOnly (0.00s)
=== RUN   TestLedgerUsageAfterAWholeRunOfDraws
    usage_behavior_test.go:254: Draws = 0, want 6
    usage_behavior_test.go:258: Sheets = 0, want 21
    usage_behavior_test.go:261: Grams = 0, want 231
    usage_behavior_test.go:270: survey: Draws = 0, want 1
    usage_behavior_test.go:273: survey: Sheets = 0, want 1
    usage_behavior_test.go:270: clean: Draws = 0, want 1
    usage_behavior_test.go:273: clean: Sheets = 0, want 2
    usage_behavior_test.go:270: deacid: Draws = 0, want 1
    usage_behavior_test.go:273: deacid: Sheets = 0, want 3
    usage_behavior_test.go:270: infill: Draws = 0, want 1
    usage_behavior_test.go:273: infill: Sheets = 0, want 4
    usage_behavior_test.go:270: flatten: Draws = 0, want 1
    usage_behavior_test.go:273: flatten: Sheets = 0, want 5
    usage_behavior_test.go:270: bind: Draws = 0, want 1
    usage_behavior_test.go:273: bind: Sheets = 0, want 6
--- FAIL: TestLedgerUsageAfterAWholeRunOfDraws (0.00s)
=== RUN   TestLedgerUsageIsStableAcrossReads
--- PASS: TestLedgerUsageIsStableAcrossReads (0.00s)
=== RUN   TestLedgerUsageOfAnEmptyStore
--- PASS: TestLedgerUsageOfAnEmptyStore (0.00s)
FAIL
FAIL	guji/internal/ledger	0.123s
FAIL

```

stderr：

```text
warning: internal/ledger/usage_behavior_test.go has type 100755, expected 100644
warning: internal/ledger/usage_behavior_test.go has type 100755, expected 100644

```

## 通过条件

通过标准：
1. 定向复现命令在修复后全部通过：go test ./internal/ledger/ -run TestLedgerUsage -count=1 -v
2. 全量回归通过：go test ./... -count=1（本仓库全量可跑，未做范围收敛）
3. go build ./...、go vet ./... 与 go test ./... 均通过
4. 仓库自带的 Dockerfile 仍可 docker build --target runtime 成功并 docker run 起来
5. 断言的是公开行为：演示数据那一条领用的四个字段精确匹配（1/12/108/1）、有行就不能全零、同一纸种四次领用累加成 1/24/216/3、三种纸互不串数、按工序汇总的两道工序各自的次数与张数、totals 等于各行之和、按工单过滤后单行的四个字段，以及一整轮六道工序走完后按纸种与按工序两个口径同时正确
6. 不得通过修改或跳过测试、放宽断言使结果变绿
7. 只把「行数」或「涉及纸种数」修对是不够的：用例逐字段核对每一行的累加值
