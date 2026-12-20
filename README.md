# Лаб 15 — Git workflow, PR review, CI

F.CSA313 Программ хангамжийн чанарын баталгаа ба тест (2026 намар)

- **Овог нэр:** З.Жаргалмаа
- **Оюутны код:** B232270005
- **GitHub:** [@jargalmaaaaa19](https://github.com/jargalmaaaaa19)
- **Гүйцэтгэсэн хэлбэр:** ганцаараа (Хэсэг 3-ын нөөц хувилбар: 1+ цагийн завсарлагын дараа өөрийн PR-ыг
  checklist-ээр review хийж, AI туслахын review-г [review-ai.md](review-ai.md)-д баримтжуулсан; Required approvals = 0)

## Орчин (`results/versions.txt`)

```text
openjdk version "17.0.21.1" 2026-11-17
OpenJDK Runtime Environment (build 17.0.21.1+2-1-24.04.1-Ubuntu)
OpenJDK 64-Bit Server VM (build 17.0.21.1+2-1-24.04.1-Ubuntu, mixed mode, sharing)
Apache Maven 3.9.9 (8e8579a9e76f7d015ee5ec7bfcdc97d260186937)
Maven home: /home/user/apache-maven-3.9.9
Java version: 17.0.21.1, vendor: Ubuntu, runtime: /usr/lib/jvm/java-17-openjdk-amd64
Default locale: en, platform encoding: UTF-8
OS name: "linux", version: "6.6.87.2-microsoft-standard-wsl2", arch: "amd64", family: "unix"
```

## CI-ийн хаалганууд (`mvn -B verify`)

1. **Checkstyle** (`validate`) — кодын хэв маяг (`checkstyle.xml`), тестийн код ч шалгагдана
2. **Surefire** (`test`) — нэгжийн тестүүд
3. **JaCoCo** (`verify`) — шугамын хамралт 80%-иас доош бол улаан

Ажлын урсгал: feature branch → PR → review → ногоон CI → squash merge. `main` руу шууд push хийх боломжгүй.

## Хэсэг 1 — Хамгаалагдсан main

Тохиргоо (`results/ruleset-main.json`):

- Ruleset: **protect-main**, Target: branch `main` (`refs/heads/main`), Enforcement: **Active**
- Require a pull request before merging — Required approvals: **0** (ганцаараа: GitHub авторыг өөрийн PR-ыг approve хийлгэдэггүй)
- Require status checks to pass — «build»
- Require branches to be up to date before merging: **Тийм**
- Block force pushes: **Тийм**
- Restrict deletions: **Тийм**
- Bypass list: **хоосон**

`main` руу шууд push хийхэд GitHub татгалзсан (`results/direct-push-rejected.txt`):

```text
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: Review all repository rules at https://github.com/jargalmaaaaa19/lab15-sqat/rules?ref=refs%2Fheads%2Fmain
remote:
remote: - Changes must be made through a pull request.
remote:
remote: - Required status check "build" is expected.
remote:
To https://github.com/jargalmaaaaa19/lab15-sqat.git
 ! [remote rejected] main -> main (push declined due to repository rule violations)
error: failed to push some refs to 'https://github.com/jargalmaaaaa19/lab15-sqat.git'
```

Татгалзсаны дараа локал commit-ыг `git reset --hard origin/main`-аар буцаасан. Хэсэг 1-ийн `results/` файлууд PR #1-ээр орсон.

## Хэсэг 2-3 — PR #1: multiply, divide

PR: https://github.com/jargalmaaaaa19/lab15-sqat/pull/1

`multiply` ба `divide` (`b == 0` үед `IllegalArgumentException`) нэмж, BVA-аар сонгосон 7 тест бичсэн
(multiply: эерэг, 0, сөрөг; divide: үлдэгдэлгүй, таслагдах `divide(-7, 2) == -3`, ±1, `assertThrows`).
Локал лог (`results/mvn-verify-pr1.txt`):

```text
[INFO] You have 0 Checkstyle violations.
[INFO] Tests run: 11, Failures: 0, Errors: 0, Skipped: 0
[INFO] All coverage checks have been met.
[INFO] BUILD SUCCESS
```

### Review-ийн олдворууд

Өөрийн PR-аа 1+ цагийн дараа `review-checklist.md`-ийн 6 чиглэлээр шалгаж, олдвор бүрийг тухайн мөрөн дээр inline
сэтгэгдлээр бичсэн; автор (би) сэтгэгдэл бүрт хариулсан. 2 олдворыг засаж (commit `3d35091`),
1 олдворыг үндэслэлтэй няцаасан.

| # | Олдвор | Checklist-ийн чиглэл | Авторын хариу (зассан / няцаасан + үндэслэл) |
|---|--------|----------------------|-----------------------------------------------|
| 1 | divide(-7, 2) нь -3 буцаана (0 руу таслана, floor биш). Javadoc-д энэ дүрэм бичигдээгүй. | 1. Зөв байдал / 3. Уншигдах байдал | **Зассан.** Зөвшөөрч байна. divide-ийн Javadoc-д 0 руу таслах дүрмийг divide(7, 2) == 3, divide(-7, 2) == -3 жишээтэй нь нэмлээ (commit 3d35091). Кодын логик өөрчлөгдөөгүй. |
| 2 | divideByZeroThrows зөвхөн exception-ий төрлийг шалгадаг, мессежийг шалгадаггүй; хуваагдагч 0 (divide(0, 5)) тестлэгдээгүй. | 2. Тестүүд | **Зассан.** Зөвшөөрч байна. assertThrows-ийн буцаасан exception-оос мессежийг assertEquals-оор шалгадаг болгож, divideZeroDividend тестийг (divide(0, 5) == 0) нэмлээ (commit 3d35091). Тест 11-ээс 12 боллоо. |
| 3 | multiply(Integer.MAX_VALUE, 2) overflow болж -2 буцаана; Math.multiplyExact ашиглах уу? | 1. Зөв байдал (BVA: хамгийн их утга) | **Няцаасан.** Няцааж байна. add, subtract ч int overflow-г мөн адил зохицуулдаггүй; зөвхөн multiply-д exception шидвэл нэг класс доторх аргуудын зан төлөв зөрүүтэй болно. Overflow-г бүх аргад нэгэн зэрэг шийдэх нь энэ PR-ын хамрах хүрээнээс гадуур тул тусдаа өөрчлөлтөөр хийх нь зөв (жижиг PR зарчим). |

Засварын дараах локал лог (`results/mvn-verify-pr1-review.txt`): [INFO] Tests run: 12, Failures: 0, Errors: 0, Skipped: 0.
Засварын commit дээр CI дахин ногоон болсны дараа **Squash and merge** хийсэн.

## Хэсэг 4 — PR #2: улаан CI-ийг зориуд үзэх

PR: https://github.com/jargalmaaaaa19/lab15-sqat/pull/2

Commit бүрийн CI-ийн дүн (`results/pr2-checks-history.txt`, PR-ын Checks түүхтэй ижил):

```text
PR #2 — commit бүрийн «build» check-ийн дүн
30b29c9  feat: percent (deliberately bad)                   build: failure
1d9cd84  style: fix percentOf naming, braces and spacing    build: failure
d34b4e1  test: percentOf tests incl. b == 0 branch          build: success
```

**1-р commit — Checkstyle улаан** (`results/pr2-1-checkstyle.txt`, 6 зөрчил):

```text
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[41,19] (naming) MethodName: Name 'Percent_Of' must match pattern '^[a-z][a-zA-Z0-9]*$'.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[42,9] (blocks) NeedBraces: 'if' construct must use '{}'s.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[43,17] (whitespace) WhitespaceAround: '*' is not followed by whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[43,17] (whitespace) WhitespaceAround: '*' is not preceded with whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[43,23] (whitespace) WhitespaceAround: '/' is not followed by whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[43,23] (whitespace) WhitespaceAround: '/' is not preceded with whitespace.
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-checkstyle-plugin:3.3.1:check (checkstyle-check) on project lab15-review-ci: You have 6 Checkstyle violations. -> [Help 1]
[INFO] BUILD FAILURE
```

**2-р commit — JaCoCo улаан** (`results/pr2-2-coverage.txt`): хэв маяг цэвэр, тестүүд ногоон, гэвч `percentOf`-ийн
3 мөр тестгүй тул хамралт 0.70 < 0.80:

```text
[INFO] You have 0 Checkstyle violations.
[INFO] Tests run: 12, Failures: 0, Errors: 0, Skipped: 0
[WARNING] Rule violated for bundle lab15-review-ci: lines covered ratio is 0.70, but expected minimum is 0.80
[INFO] BUILD FAILURE
```

**3-р commit — ногоон** (`results/pr2-3-green.txt`): `percentOf`-д `b == 0` салааг оролцуулсан 3 тест нэмсэн:

```text
[INFO] You have 0 Checkstyle violations.
[INFO] Tests run: 15, Failures: 0, Errors: 0, Skipped: 0
[INFO] All coverage checks have been met.
[INFO] BUILD SUCCESS
```

**Яагаад эхний логт JaCoCo гараагүй вэ?** Maven-ий default lifecycle-ийн үе шатууд дарааллаар ажилладаг:
`validate → initialize → compile → test → package → verify`. Checkstyle-ийн `check` goal `validate` үе шатад
холбогдсон тул хамгийн түрүүнд ажиллаж, зөрчил олмогц build-ийг зогсоосон. JaCoCo-гийн `prepare-agent` (`initialize`),
тестүүд (`test`), хамралтын `check` (`verify`) хэзээ ч эхлээгүй — `pr2-1-checkstyle.txt`-д «jacoco» гэсэн мөр
0 удаа гарсан. Тиймээс хаалгууд нэг нэгээрээ, дарааллаар нь л харагдана: эхний хаалгыг засахад
дараагийнх нь (2-р commit-д JaCoCo) илэрсэн.

PR #2-ын review (ногоон болсны дараа):

| # | Олдвор | Checklist-ийн чиглэл | Авторын хариу (зассан / няцаасан + үндэслэл) |
|---|--------|----------------------|-----------------------------------------------|
| 1 | percentOf(5, 0) нь 0 буцаадаг нь divide-тай зөрчилтэй (тэнд exception). | 1. Зөв байдал / 5. Дизайн | **Няцаасан.** Няцааж байна. Лабын даалгаварт percentOf-ийн b == 0 үед 0 буцаах зан төлөв тодорхой өгөгдсөн бөгөөд энэ нь Javadoc-д бичигдсэн, percentOfZeroDenominator тестээр баталгаажсан. Хувь тооцоолох (жишээ нь хоосон жагсаалтын хувь) хэрэглээнд 0 нь хүлээн зөвшөөрөгдөх анхдагч утга. |

## Дүгнэлт

Өөрийн PR #1-ээ нэг цагийн дараа дахин уншихад CI огт анзаараагүй гурван зүйл олдсон: `divide(-7, 2)` яг юу
буцаахыг Javadoc-д бичээгүй, 0-д хуваах тест маань зөвхөн exception-ий төрлийг шалгадаг, `multiply` overflow болж
болзошгүй байсан. Эдгээр нь бүгд Checkstyle болон 80%-ийн хамралтыг ямар ч саадгүй давсан бөгөөд ялангуяа сул тест
маань хамралтын хувийг огт бууруулаагүйг хараад хамралт өндөр байх нь тест сайн гэсэн үг биш гэдгийг ойлгосон.
Харин PR #2-ын зориуд муу кодонд `a*100.0/b`-ийн дутуу зай, `{}`-гүй `if` зэргийг нүдээр уншихад амархан алгасах
байсан бол CI 6 зөрчлийг мөр, баганатай нь, тестгүй үлдсэн 3 мөрийг 0.70 гэсэн тоогоор шууд заасан.
Хамгийн сонирхолтой нь эхний улаан логт JaCoCo огт гараагүй явдал байсан: Checkstyle-аа засмагц л дараагийн хаалга
гарч ирэхэд Maven-ий lifecycle ямар дарааллаар ажилладгийг анх удаа нүдээрээ харлаа. main руу шууд push хийх гэж
оролдоход GH013 гарч татгалзсан нь «ганц удаа шууд оруулчихъя» гэдэг зуршлыг техникийн түвшинд хаадгийг мэдрүүлсэн.
PR бүр жижиг байсан болохоор diff-ийг бүтнээр нь уншиж, CI-ийн логоос алдаагаа хэдхэн минутад олсон тул «жижиг PR,
түргэн эргэлт» зарчим миний хувьд үнэхээр батлагдлаа. Цаашид курсын төсөл дээрээ, ялангуяа багаар ажиллахдаа main-ээ
хамгаалж, PR бүрийг ногоон CI болон checklist-ээр шалгадаг болно.
