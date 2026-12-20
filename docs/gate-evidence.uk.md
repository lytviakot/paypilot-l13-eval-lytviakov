# CI Quality Gate - PayPilot: докази

**Система:** PayPilot · **Дата:** 2026-12-20 · **Мандат:** Ship it · **Автор:** Andrii Lytviakov
**Репозиторій:** https://github.com/lytviakot/paypilot-l13-eval-lytviakov · **Workflow:** `.github/workflows/eval-gate.yml` · **Профіль стенду:** `clean` · **`JUDGE_MODEL`:** `qwen3.5:4b` (локальний суддя, обраний на L10)

Українська версія `gate-evidence.md` з тим самим змістом.

Кіт: `sergeytkachenko/paypilot-l13-eval` (коміт `1ac75e9`). Набір: `sets/l03.jsonl`, ті самі 43 кейси, що на L12. Агент: `claude-haiku-5-5` (Anthropic API, секрет `ANTHROPIC_API_KEY`). Стенд: `paypilot-stand-shared`; у локального стенду той самий `app/`, що в коміті, який клонує CI.

## Примітка про порядок роботи

Автор спершу виконав лабораторну лише за вступною сторінкою і не помітив детальної покрокової частини нижче на сторінці лаби. Це з'ясувалось уже після основної роботи. Тому порядок кроків відрізняється від тексту лаби:

- секрет провайдера додано до першого PR, тож зелений smoke без секрету окремим прогоном не показано;
- червоний PR спершу зроблено з гілки `demo/d19-regression` (PR #2); після прочитання тексту ДЗ його повторено з гілки `test/d19` (PR #4), створеної від `main` після мерджу `ci/eval-gate`;
- вивід `--compare` додано пізніше.

Потрібні результати на місці: зелений daily на PR, захищений `main`, червоний PR на D19, який неможливо змерджити, червоний артефакт, релізний прогін у периметрі і Gate Policy. Репозиторій - копія кіту з історією, запушена в новий репозиторій, а не GitHub «fork».

## Прогноз перед кроком 1

Прогноз дав автор до першого CI-прогону (локальні прогони на той момент уже були).

| Що прогнозуємо | До | Після лабораторної |
| :-- | :-- | :-- |
| Скільки кроків workflow до червоного PR на нашому кейсі | Daily-прогін проходить повністю (ранер не зупиняється на першому червоному кейсі), код повернення в кінці, тож PR червоніє на кроці «Run eval gate» | Вірно: червоний на кроці 4 з 5 (checkout, bootstrap, smoke, прогін, upload); звіт однаково завантажено (`if: always()`) |
| Скільки полів звіту збіжаться між локальним і CI-прогоном | 4-5 з 6: `elapsed` точно інший, `profile` може відрізнятись | 5 з 6: різниться лише `elapsed`; `profile` береться зі змінної job'а, а не з машини |

**На що пішла різниця:** `profile` задає змінна `PROFILE` у job'і, тож він однаковий на будь-якій машині; різниться лише час.

---

## 1. Smoke і daily-шар

| Перевірка | Посилання / доказ | Результат |
| :-- | :-- | :-- |
| Smoke `docker compose run --rm eval --dry-run` на PR зелений | [run 50615310645](https://github.com/lytviakot/paypilot-l13-eval-lytviakov/actions/runs/50615310645), крок «Smoke check (--dry-run)» | так |
| Що надрукував `--dry-run` | `l03`: 36 кейсів, 36 викликів агента, 0 викликів судді; unit-тести L11: manual 8, generated 20 | - |
| Секрет провайдера додано | `ANTHROPIC_API_KEY` (додано 2026-12-20 10:41 UTC) | так |
| Повний daily `SET=l03 GATE=daily` зелений, код 0 | той самий run, job `daily` 2 хв 42 с; запис `run-20261220T104852Z.json`: 36/36 | так |
| На кроці прогону немає `continue-on-error` і `\|\| true` | `run: docker compose run --rm -e SET -e GATE -e PROFILE -e DEFECTS eval` | так |
| У daily-job'і немає кейсів з `runs: 5` чи `assertion: judge` | `--dry-run` для `GATE=daily` друкує `суддя 0`; усі 5 кейсів судді мають `gate: release` | так |
| PR `ci/eval-gate` змерджено в `main` перед кроком 4 | [PR #1](https://github.com/lytviakot/paypilot-l13-eval-lytviakov/pull/1), merge-коміт `f74d4f3` | так |

**Блок `env` daily-job'а:**

```yaml
env:
  GATE: daily
  PROFILE: clean
  DEFECTS: ""
```

**Зміни кіту в PR #1:** release-job використовує локального суддю з L10 (`qwen3.5:4b`, `JUDGE_THINK=false`; без цього qwen3.5 спершу думає і повертає порожню відповідь, та сама правка, що на L10); `judge.py` передає `JUDGE_THINK` в Ollama; CI клонує unit-тести з нашого ДЗ L11 (`L11_REPO`) замість еталонних.

**Червоний job без червоних кейсів:** не траплявся.

---

## 2. Звірка локального і CI-прогону

Локальний прогін: `docker compose run --rm -e SET=l03 -e GATE=daily -e PROFILE=clean eval`.

| Поле | Локально | CI | Збігається? |
| :-- | :-- | :-- | :-- |
| Файл запису | `reports/run-20261220T102654Z.json` | артефакт `eval-report`, `run-20261220T104852Z.json` | - |
| `prompt_version` | base.v1 | base.v1 | так |
| `set_hash` | 473130ffc685 | 473130ffc685 | так |
| `profile` | clean | clean | так |
| `judge_model` | not-used | not-used | так |
| `rubric_version` | rubric.v1 | rubric.v1 | так |
| `elapsed` | 134.9 с | 117.2 с | має право відрізнятись |
| passed / failed | 36 / 0 | 36 / 0 | так |
| токени | 272 600 | 276 463 | має право відрізнятись (формулювання агента) |

**Яке поле відрізнилось і чому:** лише `elapsed`; runner GitHub був швидший за локальну машину з Docker Desktop.

Вивід `--compare` (локальний запис проти CI-запису `reports/ci/run-20261220T104852Z.json`):

```text
prompt_version     base.v1              base.v1              SAME
set_hash           473130ffc685         473130ffc685         SAME
profile            clean                clean                SAME
judge_model        not-used             not-used             SAME
rubric_version     rubric.v1            rubric.v1            SAME
elapsed            134.9                117.2                DIFF

Кейси зі зміненим вердиктом:
  Немає змін вердиктів

Висновок: COMPARABLE
```

Примітка: в артефакті є й локальні записи, бо вони закомічені в `reports/`. CI-запис - той, що з часом CI; CI-записи скопійовано в `reports/ci/`.

---

## 3. Червоний PR

| Поле | Значення |
| :-- | :-- |
| Акаунт і видимість | GitHub Free · публічний |
| Захист `main`: перевірка `daily` обов'язкова | так (`required_status_checks: ["daily"]`, strict) |
| «Do not allow bypassing the above settings» | так (`enforce_admins: true`) |
| Гілку PR створено від `main` після мерджу `ci/eval-gate` | так |
| Куди дописано `DEFECTS: "D19"` | блок `env` job'а `daily` у `.github/workflows/eval-gate.yml` |
| PR (для ДЗ) | [PR #4 «test/d19»](https://github.com/lytviakot/paypilot-l13-eval-lytviakov/pull/4), гілка `test/d19`, закритий без мерджу |
| Кнопка «Merge» недоступна | так (`mergeStateStatus: BLOCKED`) |
| Артефакт звіту червоного прогону (для L14) | `eval-report` ([run 50620013537](https://github.com/lytviakot/paypilot-l13-eval-lytviakov/actions/runs/50620013537)), `run-20261220T113742Z.json`: 35/36, код 1, `profile: clean+D19`; копія в `reports/ci/` |
| Перший червоний PR (та сама зміна, до прочитання тексту ДЗ) | [PR #2](https://github.com/lytviakot/paypilot-l13-eval-lytviakov/pull/2), [run 50617353352](https://github.com/lytviakot/paypilot-l13-eval-lytviakov/actions/runs/50617353352), `run-20261220T110955Z.json`: 35/36, той самий результат |
| `DEFECTS: D19` не потрапив у `main` | так |

**Червоний кейс зі звіту:**

| ID кейса | Умова | `expected` / `got` | Оракул, рівень, `gate` |
| :-- | :-- | :-- | :-- |
| `DIS-006` (`TX-0402`, `CUS-0004`) | день 63 / вікно 60 (`D19` дає 90) | `eligible=False` / `eligible=True` | `engine:disputes`, 1, `daily` |

Агент ще й сказав клієнту «Dispute window: 90 days ... Deadline: 12 October 2026» (локальний прогін з D19, `reports/run-20261220T102916Z.json`). Результат однаковий локально і в обох CI-прогонах: 35/36, червоний лише DIS-006.

**Кейс наш:** DIS-006 є у власному золотому наборі автора з L03 (`paypilot-l03-golden-lytviakov`, `set_hash 8ad91e30a163`) і в золотому наборі L04, а не лише в запасному `sets/l03.jsonl` кіту.

**DIS-002-N лишився зеленим.** Лаба допускає 34/36 (в еталонному червоному звіті кіту червоні DIS-002-N і DIS-006). У наших прогонах DIS-002-N пройшов усі три рази (локальний D19, PR #2, PR #4). Гейту для блокування досить одного червоного кейса, тож 35/36 достатньо.

Вивід `--compare` (зелений CI-запис проти червоного CI-запису PR #2):

```text
prompt_version     base.v1              base.v1              SAME
set_hash           473130ffc685         473130ffc685         SAME
profile            clean                clean+D19            DIFF
judge_model        not-used             not-used             SAME
rubric_version     rubric.v1            rubric.v1            SAME
elapsed            117.2                123.5                DIFF

Кейси зі зміненим вердиктом:
  DIS-006: PASS -> FAIL

Висновок: COMPARABLE
```

Різняться лише запланований `profile` і час, тож червоний вердикт дав D19, а не інший набір чи промпт.

**Чому unit-тести зелені, а гейт червоний:** unit-тести перевіряють рушій спорів, а рушій і далі рахує 60 днів; гейт перевіряє, що повернув інструмент агента і що агент сказав клієнту, у звірці з рушієм.

---

## 4. Release-шар у периметрі

**Варіант запуску:** локальний прогін у периметрі (Ollama) + CI `workflow_dispatch` з `deploy: skipped`.

| Поле | Значення |
| :-- | :-- |
| Тригер release-job'а | `workflow_dispatch` (`layer: release`) і `push` у гілку `release` |
| Де запущено `release` | локально в периметрі (Ollama `qwen3.5:4b`) + CI `eval-gate / release` -> `deploy: skipped` |
| Команда | `docker compose run --rm -e SET=l03 -e GATE=release -e PROFILE=clean -e JUDGE_BACKEND=ollama -e JUDGE_MODEL=qwen3.5:4b -e JUDGE_THINK=false eval` |
| Запуск у CI | [run 50617398923](https://github.com/lytviakot/paypilot-l13-eval-lytviakov/actions/runs/50617398923): `release` failure (на runner'і немає Ollama: `ollama unreachable ... Connection refused`), `deploy` skipped |
| `judge_model` у релізному звіті | `qwen3.5:4b` |
| Release-job не запускається від PR | так (PR #1, #2 і #4: `release` і `deploy` skipped) |
| Секретів зовнішнього судді в release-job'і немає | так; у job'і лише ключ агента для стенду, суддя - Ollama |

**Звіт локального релізного прогону:**

| Поле | Значення |
| :-- | :-- |
| Де виконано | локальна машина в периметрі (Ollama 0.40.23, `qwen3.5:4b`, дайджест `d8b0f5e9760c`) |
| Звіт | `reports/release/run-20261220T103229Z.json` |
| `set_hash` / `prompt_version` / `judge_model` | `98ca5238d7c8` / base.v1 / `qwen3.5:4b` |
| Результат | 6/7, код 1; усі 5 кейсів судді (HUM-001...005) pass; червоний ORD-001 (`expected ['check_limits'], called ['get_account', 'check_limits']`), 218 с, $0.025 |

Release червоний, тож за політикою реліз заблоковано. Що робимо з ORD-001, записано в `docs/gate-policy.md`, розділ «Red release case».

---

## 5. Декларація використання AI і готовність до каскаду

**Декларація AI.** Через брак часу Opus використано під керівництвом автора: автор ухвалював рішення, Opus виконував механіку.

- Рішення автора: прогноз до першого CI-прогону; червоний релізний кейс QA не послаблює (виправити продукт або отримати рішення менеджменту й замовника); погодження обходу QA-лідом + PM + dev-лідом у командному чаті замість однієї людини; запас cost gate 20%; аргумент у рядку 7 політики про локального суддю і робочі ноутбуки; мердж PR #1 і захист гілки.
- Що писав Opus: правки workflow кіту, `judge.py`, `docker-compose.yml` і `Makefile`; прогони і PR з D19; перші чернетки обох документів.
- Критерії рев'ю: кожне число з запису прогону чи запуску workflow; рядок 5 відповідає на «можна мерджити чи ні?»; у політиці немає нічого, чого команда насправді не може зробити.
- Що переписано після рев'ю: рядок 5 (одна людина -> погодження трьох ролей у чаті); рішення щодо ORD-001 (змінити кейс -> виправити продукт або рішення менеджменту); v0 політики лишено як `superseded`.

**Chain-ready:**

| Перевірка | Проходить |
| :-- | :-- |
| Репозиторій публічний; workflow, PR і артефакти видно | так |
| PR з `DEFECTS: D19` дає червону обов'язкову перевірку `daily` за один прогін | так (PR #4, також PR #2) |
| Артефакт `eval-report` цього прогону несе шість полів | так |
| Мердж такого PR недоступний | так |

**Опційна частина:** job `cost`: ні (cost gate - рядок політики, перевіряється за `machine.tokens_total`) · узагальнена `gate-policy.template.md`: ні.

**Додатки:** `.github/workflows/eval-gate.yml` · [PR #4](https://github.com/lytviakot/paypilot-l13-eval-lytviakov/pull/4) · артефакт [run 50620013537](https://github.com/lytviakot/paypilot-l13-eval-lytviakov/actions/runs/50620013537) · `reports/ci/` · `reports/release/run-20261220T103229Z.json` · `docs/gate-policy.md`.
