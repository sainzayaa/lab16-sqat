# Лаб 16 — Эцсийн нэгтгэсэн даалгавар

F.CSA313 Программ хангамжийн чанарын баталгаа ба тест (2026 намар)

Оюутан: О.Сайнзаяа, Оюутны код B252270209. Ганцаарчилсан ажил (review: self-review).

## Орчин

`results/versions.txt`:

~~~text
openjdk version "25.0.2" 2026-01-20 LTS
OpenJDK Runtime Environment Temurin-25.0.2+10 (build 25.0.2+10-LTS)
OpenJDK 64-Bit Server VM Temurin-25.0.2+10 (build 25.0.2+10-LTS, mixed mode, sharing)
WARNING: A restricted method in java.lang.System has been called
WARNING: java.lang.System::load has been called by org.fusesource.jansi.internal.JansiLoader in an unnamed module (file:/Users/tselmuunzaya/tools/apache-maven-3.9.9/lib/jansi-2.4.1.jar)
WARNING: Use --enable-native-access=ALL-UNNAMED to avoid a warning for callers in this module
WARNING: Restricted methods will be blocked in a future release unless native access is enabled

Apache Maven 3.9.9 (8e8579a9e76f7d015ee5ec7bfcdc97d260186937)
Maven home: /Users/tselmuunzaya/tools/apache-maven-3.9.9
Java version: 25.0.2, vendor: Eclipse Adoptium, runtime: /Library/Java/JavaVirtualMachines/temurin-25.jdk/Contents/Home
Default locale: en_MN, platform encoding: UTF-8
OS name: "mac os x", version: "26.5.2", arch: "aarch64", family: "mac"
~~~

Кино театрын тасалбарын үнийн логик (`TicketPricing`): Javadoc нь спецификаци, хэрэгжүүлэлтэд алдаа нуугдсан.

## Эхлэлийн төлөв

- `results/mvn-verify-start.txt`: 8 тест ногоон, `BUILD SUCCESS`
- `results/jacoco-start.csv`: `LINE_MISSED = 0`, `LINE_COVERED = 18` (мөрийн хамралт 100%), `BRANCH_MISSED = 1`
- `results/pit-start.txt`: `Generated 31 mutations Killed 23 (74%)`

Хамралт 100% байсан ч код алдаатай байсан.

## Branch protection

Ruleset `protect-main` (Active): Require a pull request (approvals 0, ганцаарчилсан), Require status check **build** (up to date), Block force pushes, branch устгахыг хаасан, Bypass list хоосон. main руу шууд push хийхэд татгалзсан (`results/direct-push-rejected.txt`):

~~~text
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
~~~

## Хэсэг 1: Тест дизайн

[test-design.md](test-design.md): basePrice-ийн EP 6 анги (E1-E6), finalPrice-ийн 5 анги (F1-F5), BVA зааг (-1/0, 5/6, 17/18, 64/65, 120/121, groupSize 0/1 ба 9/10, weekend false/true), 16 мөр тестийн төлөвлөгөө. Тестээс **өмнө** тусдаа commit-оор орсон (`e9758f7 docs: test design ...`, дараа нь `9190d0d test: boundary tests ...`).

## Хэсэг 3: PR #1 — тестүүд алдааг илчилнэ

PR #1: https://github.com/sainzayaa/lab16-sqat/pull/1 (CI улаан `9190d0d` → ногоон `8ccb149`, merge).

Тест дизайныг 3 `@ParameterizedTest` болгосон, эхлэлийн 8 тестийг регресс болгож хадгалсан. `results/mvn-test-red.txt`: `Tests run: 23, Failures: 4`.

| Алдаа № | Мөр / код | Спецификаци | Тест яаж барив (`results/mvn-test-red.txt`) | Төрөл | Засварын commit |
|---|---|---|---|---|---|
| 1 | 36: `if (age <= 6)` | 0-5 нас үнэгүй, 6 нас 5000 | `basePriceAtBoundaries[3]` basePrice(6): `expected: <5000> but was: <0>` | Зааг (off-by-one) | `fc10b4f` → `age <= 5` |
| 2 | 42: `if (age > 65)` | 65-120 нас 4000 | `basePriceAtBoundaries[7]` basePrice(65): `expected: <4000> but was: <10000>` | Зааг (`>` / `>=`) | `f24bae1` → `age >= 65` |
| 3 | 55: `price = price + price / 20;` | weekend бол 20% нэмэгдэл | `finalPriceAtBoundaries[4]` finalPrice(30, true, 1): `expected: <12000> but was: <10500>`; `finalPriceAtBoundaries[5]` finalPrice(30, true, 10): `expected: <10200> but was: <8925>` | Тогтмол (5% ↔ 20%) | `aa583a8` → `price / 5` |

4 улаан тест, 3 алдаа: алдаа #3 хоёр тестийг унагаасан (10500 × 85 / 100 = 8925). Засвар бүр тусдаа commit, зөвхөн `src/main/.../TicketPricing.java` өөрчлөгдсөн (3 мөр). Засвар бүрийн дараа улаан тест 4 → 3 → 2 → 0 болсон. `results/mvn-verify-fixed.txt`: `Tests run: 23, Failures: 0`, `All coverage checks have been met`, `BUILD SUCCESS`.

## Хэсэг 4: PR #2 — mutation score

PR #2: https://github.com/sainzayaa/lab16-sqat/pull/2 (CI ногоон, merge).

| | Generated | Killed | Score | Файл |
|---|---|---|---|---|
| Эхлэл (8 тест) | 31 | 23 | 74% | `results/pit-start.txt` |
| PR #1-ийн дараа | 31 | 31 | 100% | `results/pit-before.txt` |
| Нэмэлт тестийн дараа | 31 | 31 | 100% | `results/pit-after.txt` |

PR #1-ийн дараа амьд мутант үлдээгүй тул алах мутант байсангүй.

| Мутант | Эхлэлийн тест | Нэмсэн тест |
|---|---|---|
| `age <= 5` → `age < 5` | 3 насанд хоёулаа 0 гарна, баригдахгүй | 5 насанд 0 биш 5000 гарна, баригдана |
| `price / 5` → `price * 5` | 60000 > 10000 тул баригдахгүй | 60000 ≠ 12000, баригдана |
| `price / 5` → `price / 4` | 12500 > 10000 тул баригдахгүй | 12500 ≠ 12000, баригдана |

### Яагаад 74% → 100% болсон бэ?

Эхний 8 тестэд би 3, 12, 30, 70 гэсэн бүлгийн дундах насуудыг авсан байсан.
Тэгэхээр `age <= 5`-ийг `age < 5` болгоход 3 насны хариу хэвээрээ, тест юу ч
мэдээгүй. 5 насыг шалгамагц 0 гарах ёстой газар 5000 гарч, мутант баригдсан.

`weekendCostsMore` тест амралтын өдөр илүү үнэтэй эсэхийг л хардаг, яг хэд
болохыг шалгадаггүй. Тиймээс үнэ 60000 болчихсон байхад ч ногоон хэвээр байсан.
`finalPrice(30, true, 1) == 12000` гэж яг дүнгээр нь шалгахад баригдсан.

Эндээс харахад тест кодыг ажиллуулж байгаа нь алдааг нь барина гэсэн үг биш юм
байна. Надад заагийн утга, яг дүнгийн шалгалт дутуу байсан.

### Нэмэлт тест

Амралтын өдрийн нэмэгдлийг зөвхөн том хүн дээр шалгасан байсан тул хүүхэд,
ахмад, бүлгийн хөнгөлөлттэй хослуулж 3 тест нэмсэн (`Tests run: 26`).

| Тест | Бодолт | Хариу |
|---|---|---|
| `finalPrice(12, true, 1)` | 5000 + 1000 | 6000 |
| `finalPrice(70, true, 1)` | 4000 + 800 | 4800 |
| `finalPrice(12, true, 10)` | 6000 × 85 / 100 | 5100 |

## Review

PR #1 дээр review-checklist.md-ийн дагуу 3 inline self-review сэтгэгдэл: **[2. Тестүүд]** `weekendCostsMore`-ийн сул assert, **[1. Зөв байдал]** бүхэл хуваалтын таслалт (дугуйруулах дүрэм спецэд алга), **[3. Уншигдах байдал]** нас, хувийн "magic number"-ийг нэртэй тогтмол болгох санал.

## Дүгнэлт

Заагийн утгын шинжилгээ (BVA) алдаа #1-ийг (`age <= 6`, 6 настай хүүхэд үнэгүй болж байсан) ба алдаа #2-ыг (`age > 65`, 65 настай хүн ахмадын үнэ авахгүй байсан) барьсан. Алдаа #3-ыг (амралтын өдрийн нэмэгдэл 20% биш, 5% байсан) 12000, 10200 гэсэн яг дүнг шалгасан тестүүд илрүүлсэн.
Эдгээр тест алдаа нуугдаж байсан 6 ба 65 насны заагийг шалгаагүй. Мөн `weekendCostsMore` тест амралтын өдрийн үнэ ердийн үнээс их (`>`) эсэхийг л шалгадаг тул нэмэгдэл 5% байхад ч ногоон байсан. Иймээс тест ногоон байх нь код спецификацид нийцэж байгааг батлахгүй.
Хамралт нь тестийн явцад код ажилласан эсэхийг, mutation score нь код өөрчлөгдөхөд тест унаж байгаа эсэхийг хэмждэг. Эхлэлд мөрийн хамралт 100% байсан ч (салааны хамралт 1 салаа дутуу) mutation score 74% (23/31) байсан, өөрөөр хэлбэл 8 мутантыг нэг ч тест анзаараагүй. Заагийн болон яг дүнгийн тест нэмсний дараа mutation score 100% (31/31) болсон.
Эхлээд спецификациас тестээ зохиож, улаан тестээр алдааг нотлоод, алдаа бүрийг тусдаа commit-оор засна. Дараа нь PR нээж, CI ногоон болж, код хянагдсаны дараа merge хийвэл алдаа `main` салбарт орох эрсдэл буурч, нэмсэн тестүүд регрессээс хамгаална.

## Командууд

```bash
mvn verify
mvn test-compile org.pitest:pitest-maven:mutationCoverage
```
