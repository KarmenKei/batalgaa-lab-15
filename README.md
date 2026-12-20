# Лаборатори 15. Git workflow, PR review ба CI

**Ц.Бэлгүтэй · B232270053**

F.CSA313 — Программ хангамжийн чанарын баталгаа ба тест, 2026 он

Ганцаарчилсан хувилбар · [KarmenKei](https://github.com/KarmenKei)

## Ажиллуулсан орчин

[Локал орчны хувилбарууд](results/versions.txt)

```text
openjdk version "23.0.2" 2025-01-21
OpenJDK Runtime Environment Homebrew (build 23.0.2)
OpenJDK 64-Bit Server VM Homebrew (build 23.0.2, mixed mode, sharing)
Apache Maven 3.9.9 (8e8579a9e76f7d015ee5ec7bfcdc97d260186937)
Maven home: /opt/homebrew/Cellar/maven/3.9.9/libexec
Java version: 23.0.2, vendor: Homebrew, runtime: /opt/homebrew/Cellar/openjdk/23.0.2/libexec/openjdk.jdk/Contents/Home
Default locale: en_US, platform encoding: UTF-8
OS name: "mac os x", version: "14.5", arch: "aarch64", family: "mac"
```

Локал орчинд JDK 23-аар Java 17-д зориулан хөрвүүлсэн. [GitHub Actions](.github/workflows/ci.yml) дээр Ubuntu, Temurin 17 ашигласан. Аль алинд нь `mvn -B verify` ажиллуулсан.

## 1. Үндсэн салбарын хамгаалалт

[Эхний шалгалтаар](results/mvn-verify-start.txt) 4 тест тэнцэж, Checkstyle зөрчил илрүүлээгүй, JaCoCo-ийн босгыг давсан. [GitHub дээрх эхний build](https://github.com/KarmenKei/batalgaa-lab-15/actions/runs/50645615003) амжилттай дууссаны дараа [Lab 15 main](https://github.com/KarmenKei/batalgaa-lab-15/rules?ref=refs%2Fheads%2Fmain) дүрмийг идэвхжүүлсэн.

- Дүрэм зөвхөн `main` салбарт үйлчилнэ. Дүрмийг тойрох эрхтэй хэрэглэгч, баг байхгүй.
- Өөрчлөлт бүр pull request-ээр орно. Ганцаарчилсан хувилбарт шаардах зөвшөөрлийн тоо 0.
- `build` шалгалт амжилттай дууссан, мөн салбар нь `main`-ийн сүүлийн өөрчлөлтийг авсан байх ёстой.
- Force push хийхийг хориглосон.

Туршилтын commit-ийг шууд push хийхэд GitHub [дараах хариуг](results/direct-push-rejected.txt) өгсөн.

```text
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
remote: - Required status check "build" is expected.
```

## 2. Үржих, хуваах үйлдэл

[PR #1](https://github.com/KarmenKei/batalgaa-lab-15/pull/1)-д `multiply`, `divide` болон зургаан тест нэмсэн. `divide(-7, 2)` нь −3 гарна. Хуваагч тэг үед `IllegalArgumentException` шиднэ. [Эхний 10 тест](results/mvn-verify-pr1.txt) бүгд тэнцсэн.

## 3. Кодын хяналт

[AI review](review-ai.md)-ийн гурван саналыг [шалгах хуудас](review-checklist.md)-тай тулгаж, тусдаа хуулбарт алдаа оруулан туршсан. PR дээрх сэтгэгдэл, хариултыг нэг бүртгэлээс оруулсан. Ганцаарчилсан хяналтын өмнө нэг цагийн завсарлага авч амжаагүй.

| Олдвор | Шалгах чиглэл | Шийдвэр ба үндэслэл |
|---|---|---|
| [Сөрөг хуваагчийн жишээ алга](https://github.com/KarmenKei/batalgaa-lab-15/pull/1#discussion_r4993723176) | Зөв байдал, хязгаарын утга | Зассан. Хуваагч −1, 1 байх хоёр жишээ нэмсэн. Ингэснээр `b <= 0` гэсэн буруу нөхцөлийг илрүүлнэ. |
| [Алдааны тайлбар шалгагдаагүй](https://github.com/KarmenKei/batalgaa-lab-15/pull/1#discussion_r4993725909) | Тест, алдааны зам | Зассан. `assertThrows`-оор авсан алдааны тайлбарыг “0-д хуваах боломжгүй” гэсэн утгатай тулгасан. |
| [Хоёр сөрөг тоог үржүүлээгүй](https://github.com/KarmenKei/batalgaa-lab-15/pull/1#discussion_r4993728706) | Тест, тэмдгийн хослол | Зассан. `multiply(-4, -3)` нь 12 гарахыг шалгасан. Нэг сөрөг тоотой жишээ энэ алдааг илрүүлээгүй. |

[Засварын дараа](results/mvn-verify-pr1-review.txt) 12 тест тэнцэж, [build](https://github.com/KarmenKei/batalgaa-lab-15/actions/runs/50645984875) ногоон болсон.

## 4. Хувь бодох үйлдэл ба CI-ийн дараалал

[PR #2](https://github.com/KarmenKei/batalgaa-lab-15/pull/2)-ын гурван commit тус бүр дээр `mvn -B verify` ажиллуулсан. Эхний хоёр commit дээр GitHub нэгтгэхийг хориглосон.

| Commit | Checkstyle | JUnit | JaCoCo, мөрийн хамралт | GitHub Actions |
|---|---|---|---|---|
| [76076c8](results/pr2-1-checkstyle.txt) · Анхны хувилбар | 6 зөрчил | Эхлээгүй | Эхлээгүй | [Улаан](https://github.com/KarmenKei/batalgaa-lab-15/actions/runs/50646209059) |
| [a3b4792](results/pr2-2-coverage.txt) · Хэв маяг зассан | 0 зөрчил | 12/12 | [7/10 буюу 70%](results/pr2-2-jacoco.csv) | [Улаан](https://github.com/KarmenKei/batalgaa-lab-15/actions/runs/50646309738) |
| [d73c403](results/pr2-3-green.txt) · Тест нэмсэн | 0 зөрчил | 15/15 | [10/10 буюу 100%](results/pr2-3-jacoco.csv) | [Ногоон](https://github.com/KarmenKei/batalgaa-lab-15/actions/runs/50646396012) |

### Эхний шалгалт яагаад JaCoCo-д хүрээгүй вэ?

[Төслийн тохиргоонд](pom.xml) Checkstyle нь Maven-ийн `validate` шатанд ажиллана. Нэр, хаалт болон операторын хоёр талын зайг шалгахад дараах зургаан зөрчил гарсан.

```text
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[31,19] (naming) MethodName: Name 'Percent_Of' must match pattern '^[a-z][a-zA-Z0-9]*$'.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[32,9] (blocks) NeedBraces: 'if' construct must use '{}'s.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[33,17] (whitespace) WhitespaceAround: '*' is not followed by whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[33,17] (whitespace) WhitespaceAround: '*' is not preceded with whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[33,23] (whitespace) WhitespaceAround: '/' is not followed by whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[33,23] (whitespace) WhitespaceAround: '/' is not preceded with whitespace.
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-checkstyle-plugin:3.3.1:check (checkstyle-check) on project lab15-review-ci: You have 6 Checkstyle violations. -> [Help 1]
```

Энэ шатанд build зогссон тул `initialize` шатны JaCoCo агент ч ачаалагдаагүй. Иймээс эхний логт `test` шатны Surefire болон `verify` шатны JaCoCo тайлан, шалгалтын мөр байхгүй.

### Тестүүд тэнцсэн ч хамралт яагаад буурав?

Методын нэрийг `percentOf` болгож, `if`-ийн хаалт болон операторын зайг засав. Өмнөх 12 тест шинэ методыг дуудаагүй учраас гурван мөр ажиллаагүй үлдсэн.

```text
[INFO] You have 0 Checkstyle violations.
[INFO] Tests run: 12, Failures: 0, Errors: 0, Skipped: 0
[WARNING] Rule violated for bundle lab15-review-ci: lines covered ratio is 0.70, but expected minimum is 0.80
[INFO] BUILD FAILURE
```

### Эцсийн шалгалт

`percentOf(1, 8)` нь 12.5, `percentOf(5, 0)` нь 0, хоёр аргумент хоёулаа `Integer.MAX_VALUE` үед хариу 100 болохыг шалгав.

```text
[INFO] You have 0 Checkstyle violations.
[INFO] Tests run: 15, Failures: 0, Errors: 0, Skipped: 0
[INFO] All coverage checks have been met.
[INFO] BUILD SUCCESS
```

[Мөрийн хяналтаар](https://github.com/KarmenKei/batalgaa-lab-15/pull/2#discussion_r4993748519) `100.0`-ийг `100` болгож болох эсэхийг шалгав. Түр хуулбар дээр `int` үржүүлэлт, хуваалт хийснээр 12.5-ын оронд 12, том утгын жишээнд 100-ын оронд 0 гарсан. Хоёр тест хоёулаа алдааг илрүүлсэн тул `100.0`-ийг хэвээр үлдээв.

## Дүгнэлт

Эхний PR дээр бүх мөрийг ажиллуулсан ч сөрөг хуваагчийг хориглосон алдааг 10 тестийн аль нь ч илрүүлээгүй. Кодыг уншиж, тэгийн хоёр талын утгыг сонгосноор энэ алдааг барих тесттэй болсон. Харин Checkstyle нэг мөрөнд дутсан дөрвөн зайг тус бүрээр нь зааж өгсөн. JaCoCo өмнөх бүх тест тэнцсэн үед ч шинэ гурван мөр огт ажиллаагүйг тоогоор харууллаа. Хэв маяг, тестийн өөрчлөлтийг тусдаа commit болгосноор аль засвар ямар үр дүнд хүргэснийг шууд харж чадсан. Жижиг PR үүсгэж, өөрчлөлт бүрийн дараа шууд шалгах нь алдааны шалтгааныг олоход тусаллаа. Курсын төсөлдөө `main` салбарыг хамгаалж, шинэ үйлдэл бүрийн хязгаарын утгыг PR дээр шалгаж хэвшинэ.
