# Лаб 15 — Git workflow, PR review, CI

F.CSA313 Программ хангамжийн чанарын баталгаа ба тест (2026 намар)

- **Овог нэр:** Батсүх Үнэнхүү
- **Оюутны код:** B200910012
- **GitHub:** [senior-d-eveloper](https://github.com/senior-d-eveloper)
- **Гүйцэтгэсэн хувилбар:** ганцаарчилсан (хамтрагчгүй) — өөрийн review + AI review

### Орчны хувилбар (`results/versions.txt`)

```text
openjdk version "17.0.17" 2025-10-21
OpenJDK Runtime Environment Homebrew (build 17.0.17+0)
OpenJDK 64-Bit Server VM Homebrew (build 17.0.17+0, mixed mode, sharing)
Apache Maven 3.9.16 (2bdd9fddda4b155ebf8000e807eb73fd829a51d5)
Maven home: /opt/homebrew/Cellar/maven/3.9.16/libexec
Java version: 17.0.17, vendor: Microsoft, runtime: /Users/unee/Library/Java/JavaVirtualMachines/ms-17.0.17/Contents/Home
Default locale: en_MN, platform encoding: UTF-8
OS name: "mac os x", version: "26.6.2", arch: "x86_64", family: "mac"
```

## Төслийн тухай

Maven төсөл: энгийн тооны машин + гурван хаалгатай CI (`mvn -B verify`):

1. **Checkstyle** (`validate` үе шат) — кодын хэв маяг (`checkstyle.xml`), тестийн кодыг ч шалгана
2. **Surefire** (`test` үе шат) — нэгжийн тестүүд
3. **JaCoCo** (`verify` үе шат) — шугамын хамралт **80%-иас доош** бол улаан

Эхлэлийн байдал (`results/mvn-verify-start.txt`): `You have 0 Checkstyle violations.`, `Tests run: 4`, `All coverage checks have been met.`, `BUILD SUCCESS`.

## Хэсэг 1: Хамгаалагдсан main

`main` branch дээр **protect-main** нэртэй ruleset (Enforcement: **Active**) тохируулсан:

| Дүрэм | Тохиргоо |
|---|---|
| Require a pull request before merging | идэвхтэй, Required approvals = **0** (ганцаараа, GitHub авторыг өөрийн PR-ыг approve хийлгэдэггүй) |
| Require status checks to pass | **build** (GitHub Actions) |
| Require branches to be up to date before merging | идэвхтэй |
| Block force pushes | идэвхтэй |
| Restrict deletions | идэвхтэй |
| Bypass list | **хоосон** |

`main` руу шууд push хийхэд GitHub татгалзсан (`results/direct-push-rejected.txt`):

```text
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
remote: - Required status check "build" is expected.
 ! [remote rejected] main -> main (push declined due to repository rule violations)
```

Үүний дараа локал commit-ыг `git reset --hard origin/main`-ээр буцаасан. Хэсэг 1-ийн `results/` файлууд PR #1-ээр орсон.

## Хэсэг 2-3: PR #1 — multiply, divide ба review

**PR #1:** https://github.com/senior-d-eveloper/lab15-sqat/pull/1 (Squash and merge, ногоон CI)

- `multiply(int, int)`, `divide(int, int)` нэмсэн; `b == 0` үед `IllegalArgumentException("0-д хуваах боломжгүй")`.
- Тестүүд: multiply — эерэг, 0, сөрөг, хоёр сөрөг, overflow; divide — энгийн, `divide(-7, 2) == -3`, `divide(7, 3) == 2`, `assertThrows`-оор 0-д хуваах, `Integer.MIN_VALUE / -1` overflow. Нийт 14 тест (`results/mvn-verify-pr1.txt`).
- Commit-ууд: `feat: multiply and divide with tests` → `fix: guard multiply/divide against int overflow (review feedback)` → `docs: AI review findings and decisions for PR #1`.

### Review-ийн олдворууд (өөрийн review, inline)

| Олдвор | Checklist-ийн чиглэл | Авторын хариу |
|---|---|---|
| `Calculator.java:23` `return a * b;` — `multiply(Integer.MAX_VALUE, 2)` нь overflow болж алдаагүйгээр `-2` буцаана, тест байхгүй | 1. Зөв байдал (BVA) | **Зассан** (a0aebf3): `Math.multiplyExact` ашиглаж overflow үед `ArithmeticException`, `multiplyOverflowThrows` тест нэмсэн |
| `Calculator.java:35` `return a / b;` — `divide(Integer.MIN_VALUE, -1)` int-д багтахгүй тул `Integer.MIN_VALUE` буцаана | 2. Тестүүд (BVA) | **Зассан** (a0aebf3): тусгай шалгалтаар `ArithmeticException`, `divideMinValueByMinusOneThrows` тест нэмсэн; `b == 0` үед шаардлагын дагуу `IllegalArgumentException` хэвээр |

### AI review-ийн олдворууд (`review-ai.md`)

| Олдвор | Checklist-ийн чиглэл | Авторын хариу |
|---|---|---|
| `multiply` overflow | 1. Зөв байдал | **Зассан** — өөрийн review-тэй давхацсан |
| `divide(Integer.MIN_VALUE, -1)` overflow | 1. Зөв байдал / 2. Тестүүд | **Зассан** — өөрийн review-тэй давхацсан |
| `IllegalArgumentException` биш `ArithmeticException` ашиглах | 5. Дизайн | **Няцаасан** — лабын шаардлага `IllegalArgumentException`-ийг заасан |
| Javadoc-д `@param`, `@return` дутуу | 3. Уншигдах байдал | **Няцаасан** — `add`, `subtract`-ийн хэв маягтай нийцтэй, Checkstyle шаардаагүй |
| Код ба `results/` нэг PR-д холилдсон | 6. Процесс | **Няцаасан** — хамгаалагдсан main тул `results/` зөвхөн PR-аар орно |
| Тестэд алдааны мессежийг хатуу бичсэн | 2. Тестүүд | **Няцаасан** — мессеж нь шаардлагад заасан гэрээний хэсэг |

## Хэсэг 4: PR #2 — улаан CI-ийг зориуд үзэх

**PR #2:** https://github.com/senior-d-eveloper/lab15-sqat/pull/2 (3 commit, Squash and merge)

| Commit | CI | Гол мөр | Файл |
|---|---|---|---|
| `5bce773` feat: percent (deliberately bad) | 🔴 Checkstyle | `You have 6 Checkstyle violations.` | `results/pr2-1-checkstyle.txt` |
| `42ac092` style: fix percentOf naming, braces and spacing | 🔴 JaCoCo | `lines covered ratio is 0.75, but expected minimum is 0.80` | `results/pr2-2-coverage.txt` |
| `a0aed9d` test: percentOf tests including b == 0 branch | 🟢 | `Tests run: 17`, `All coverage checks have been met.` | `results/pr2-3-green.txt` |

### 1-р commit — Checkstyle-ийн 6 зөрчил

```text
Calculator.java:[46,19] (naming) MethodName: Name 'Percent_Of' must match pattern '^[a-z][a-zA-Z0-9]*$'.
Calculator.java:[47,9] (blocks) NeedBraces: 'if' construct must use '{}'s.
Calculator.java:[48,17] (whitespace) WhitespaceAround: '*' is not followed by whitespace.
Calculator.java:[48,17] (whitespace) WhitespaceAround: '*' is not preceded with whitespace.
Calculator.java:[48,23] (whitespace) WhitespaceAround: '/' is not followed by whitespace.
Calculator.java:[48,23] (whitespace) WhitespaceAround: '/' is not preceded with whitespace.
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-checkstyle-plugin:3.3.1:check (checkstyle-check)
        on project lab15-review-ci: You have 6 Checkstyle violations.
```

### 2-р commit — JaCoCo-ийн хаалга

```text
[INFO] You have 0 Checkstyle violations.
[INFO] Tests run: 14, Failures: 0, Errors: 0, Skipped: 0
[WARNING] Rule violated for bundle lab15-review-ci: lines covered ratio is 0.75, but expected minimum is 0.80
[INFO] BUILD FAILURE
```

Удирдамжид 0.70 гэж заасан боловч PR #1-ийн review-ийн засвараар (overflow шалгалтууд) кодын мөрийн тоо нэмэгдсэн тул тестгүй 3 мөрийн эзлэх хувь багасаж **0.75** гарсан. Хаалга мөн л унасан.

### 3-р commit — ногоон

`percentOf`-д 3 тест (`1/4 = 25%`, `1/3 ≈ 33.33%`, `b == 0 → 0`) нэмснээр `Tests run: 17`, `All coverage checks have been met.`, `BUILD SUCCESS`.

### Яагаад эхний логт JaCoCo гараагүй вэ? (Maven lifecycle)

Maven-ий default lifecycle үе шатуудыг дараалан гүйцэтгэдэг: `validate → compile → test → package → verify`. `pom.xml`-д Checkstyle-ийн `check` goal нь **`validate`** үе шатанд, JaCoCo-ийн `check` goal нь **`verify`** үе шатанд холбогдсон. Аль нэг үе шат унавал Maven дараагийн үе шат руу шилждэггүй тул 1-р commit-д build хамгийн эхний `validate` дээр зогсож, тест ч ажиллаагүй, JaCoCo-ийн `verify` хүртэл хүрээгүй. Тиймээс хаалгуудыг нэг нэгээр нь харахын тулд эхлээд хэв маягийг засаж (2-р commit), дараа нь тест нэмэх (3-р commit) шаардлагатай болсон.

## Дүгнэлт

Review нь CI-ийн хэзээ ч барьж чадахгүй зүйлийг олсон: `multiply(Integer.MAX_VALUE, 2)` болон `divide(Integer.MIN_VALUE, -1)`-ийн overflow. Энэ код Checkstyle-ийг давж, бүх тест ногоон, хамралт 80%-иас дээш байсан ч буруу үр дүн буцааж байсан, учир нь CI зөвхөн бидний бичсэн тестийг л шалгадаг. Харин CI хүний нүдээр хялбар алгасдаг зүйлсийг механикаар барьсан: `Percent_Of` нэр, `{}`-гүй `if`, операторын зай болон тестгүй мөрүүд, мөн улаан үед merge товчийг түгжсэн. PR бүр жижиг (нэг-хоёр метод, 3 хүртэл commit) байсан тул review хэдхэн минутад хийгдэж, засварын commit шууд CI-гээр баталгаажсан нь Лекц 15-ын "жижиг PR, түргэн эргэлт" зарчмыг батлав. AI review хоёр бодит олдворыг зөв олсон ч бусад дөрвөн олдвор нь лабын шаардлага, контекстыг мэдэхгүйгээс үүдсэн худал дохио байсан. Ганцаараа review хийх нь хамтрагчийн шинэ нүдийг бүрэн орлохгүй ч checklist дагаснаар хилийн утгыг системтэйгээр шалгахад тусалсан. Энэ процессыг (хамгаалагдсан main, PR, checklist review, CI) курсын болон цаашдын төслүүддээ хэрэглэнэ.

## Локал ажиллуулах

```bash
mvn -B verify
```

## Ажлын урсгал

Шууд `main`-д push хийхгүй: feature branch → PR → review (`review-checklist.md`) → CI ногоон → merge.
