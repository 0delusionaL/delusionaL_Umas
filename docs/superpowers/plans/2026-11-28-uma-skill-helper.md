# Uma Skill Helper: план реализации

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Windows-программа на русском, которая под выбранную цель («где будет бегать») ставит лучшие приоритетные скиллы перед Independent Training и покупает лучший набор скиллов в конце карьеры, читая экран игры.

**Architecture:** Чистая логика (условия скиллов → применимость → ценность → рюкзак) отделена от зрения (OCR снимков в эталонной рамке 1456×819) и от ввода (интерфейс `GameIO`, Windows-реализация через ctypes). Данные GameTora раз в сутки нормализует GitHub Action в `data/`, программа берёт их оттуда с откатом на прямую сборку, кэш и встроенную копию. Сценарии «до/после забега» — это `flows/`, которые управляют игрой через `GameIO` и проверяют каждый шаг.

**Tech Stack:** Python 3.12, Tkinter, Pillow, numpy, pytesseract (+Tesseract 5), requests, mss (только Windows), pytest, PyInstaller, GitHub Actions.

**Spec:** `docs/superpowers/specs/2026-11-28-uma-skill-helper-design.md`

## Global Constraints

- Платформа: Windows 10/11, Steam-версия Global, интерфейс игры на английском. Интерфейс программы — на русском.
- Python 3.12. Зависимости рантайма: только `requests`, `Pillow`, `numpy`, `pytesseract`, `mss` (mss импортируется только в `game/win.py`). Dev: `pytest`.
- Все координаты в коде и в этом плане даны в эталонной рамке **1456×819** (клиентская область окна игры). Перевод в пиксели делает `Frame`.
- **Нажатие** = мышь вниз → сдвиг на +1 px по x → мышь вверх, 40 мс между событиями. Обычный клик не использовать.
- **Прокрутка списка** = свайп по x=400: вверх от y=640 до y=330, вниз от y=330 до y=640, 0.35 с.
- **Запрещено нажимать:** Complete Career, Finish, Reroll, Start!, всё с карáтами или TP. Перед любым нажатием проверяется, что открыт ожидаемый экран и окно игры активно.
- F12 — немедленная остановка (проверка перед каждым действием).
- Wit до забега принимается равным **600**.
- Данные: не чаще раза в 24 ч из `https://raw.githubusercontent.com/0delusionaL/delusionaL_Umas/main/data/`; GameTora: манифест `https://gametora.com/data/manifests/umamusume.json`, файлы `https://gametora.com/data/umamusume/{name}.{hash}.json`.
- Коды игры: `running_style` 1 Front, 2 Pace, 3 Late, 4 End; `distance_type` 1 Sprint, 2 Mile, 3 Medium, 4 Long; `ground_type` 1 Turf, 2 Dirt; `rotation` 1 по часовой, 2 против, 4 прямая; `season` 1–4 весна–зима, 5 сакура; `weather` 1–4 солнце, облачно, дождь, снег; `ground_condition` 1 Firm, 2 Good, 3 Soft, 4 Heavy.
- Коды эффектов: 1–5 статы (зелёные), 9 восстановление (отрицательное — дебафф), 10/14 старт, 21/22 текущая скорость, 27 целевая скорость, 28 смена полосы, 31 ускорение. Значения эффектов в единицах ×10000, `base_time` в 1/10000 с.
- Условия скиллов: `&` = И, `@` = ИЛИ, операторы `== != >= <= > <`.

## Review Focus

1. **OCR прочитал не то имя или цену → покупка не того.** Ожидание: нераспознанные строки не покупаются, после каждого нажатия очки должны уменьшиться ровно на цену, иначе Reset и остановка. Тест в Task 9: `test_apply_aborts_and_resets_on_sp_mismatch`.
2. **Окно не 16:9, другое разрешение или DPI.** Ожидание: при 2560×1440 и 1920×1080 координаты верные, при 4:3 — отказ с понятным сообщением. Тест в Task 6: `test_frame_scales_and_rejects_bad_aspect`.
3. **Пользователь переключил окно или игра сменила экран посреди покупки.** Ожидание: до нажатия программа видит, что окно не активно или экран не тот, и останавливается. Тест в Task 9: `test_apply_stops_when_not_foreground`.
4. **Нет интернета или GameTora поменяла формат.** Ожидание: программа работает на кэше или встроенной копии и сообщает об этом. Тест в Task 3: `test_load_falls_back_through_sources`.
5. **Бесконечная или неполная прокрутка магазина.** Ожидание: остановка после 2 свайпов без новых строк и не больше `max_swipes`. Тест в Task 9: `test_scan_stops_when_list_stops_growing`.

---

## Карта файлов

```
pyproject.toml                       пакет umahelper, зависимости, pytest
src/umahelper/__init__.py            __version__
src/umahelper/app.py                 точка входа (GUI)
src/umahelper/update.py              проверка новой версии в GitHub Releases
src/umahelper/data/schema.py         dataclass'ы данных + (де)сериализация
src/umahelper/data/gametora.py       загрузка и нормализация GameTora
src/umahelper/data/wiki_eval.py      очки рейтинга с umamusu.wiki
src/umahelper/data/store.py          кэш, обновление, откаты
src/umahelper/logic/conditions.py    разбор условий, статическая применимость
src/umahelper/logic/targets.py       цели и бегунья → факты для условий
src/umahelper/logic/scoring.py       ценность скилла
src/umahelper/logic/weights.json     веса оценки
src/umahelper/logic/optimizer.py     группы предложений и рюкзак
src/umahelper/logic/priority.py      выбор приоритетных скиллов
src/umahelper/vision/frame.py        эталонная рамка и масштаб
src/umahelper/vision/ocr.py          обёртка Tesseract
src/umahelper/vision/screens.py      определение экрана
src/umahelper/vision/matching.py     нечёткое сопоставление с базой
src/umahelper/vision/shop.py         строки магазина Learn и очки
src/umahelper/vision/stats.py        статы из Training Log, имя тренируемой
src/umahelper/vision/choose_skills.py строки окна Choose Skills
src/umahelper/game/io_base.py        протокол GameIO, исключения
src/umahelper/game/fake.py           FakeGameIO для тестов
src/umahelper/game/win.py            Windows: окно, снимок, SendInput, F12
src/umahelper/flows/post_run.py      «После забега»
src/umahelper/flows/pre_run.py       «Перед забегом»
src/umahelper/ui/texts.py            русские строки
src/umahelper/ui/viewmodel.py        форма → Target/Runner, план → строки
src/umahelper/ui/main_window.py      окно Tkinter
tools/build_data.py                  сборка data/ для CI
data/                                нормализованная база (коммитит CI)
packaging/uma_helper.spec            PyInstaller
.github/workflows/ci.yml             тесты (ubuntu)
.github/workflows/data.yml           ежедневная база
.github/workflows/release.yml        сборка .exe по тегу v*
tests/fixtures/screens/*.jpg         снимки игры из сессии 28.11
tests/fixtures/gametora/*.json       выдержки из реальной базы
```

---

### Task 1: Каркас проекта и разбор условий

**Files:**
- Create: `pyproject.toml`, `src/umahelper/__init__.py` (`__version__ = "0.1.0"`), `src/umahelper/logic/__init__.py`, `src/umahelper/logic/conditions.py`, `.github/workflows/ci.yml`, `.gitignore`
- Test: `tests/logic/test_conditions.py`

**Interfaces:**
- Produces:
  - `Clause = tuple[str, str, int]`
  - `parse(cond: str) -> list[list[Clause]]` — пустая строка → `[[]]`
  - `class Tri(IntEnum): NO = 0; MAYBE = 1; YES = 2`
  - `Facts = dict[str, frozenset[int] | None]` — `None` = факт неизвестен; множество = «любое из»
  - `STATIC_VARS = frozenset({"running_style", "distance_type", "ground_type", "track_id", "rotation", "season", "weather", "ground_condition", "is_basis_distance", "is_dirtgrade"})`
  - `applicability(cond: str, precondition: str, facts: Facts) -> Tri`

- [ ] **Step 1: Write the failing tests**

```python
def test_parse_or_and():
    assert parse("phase==1&order_rate<=50@phase==2") == [[("phase","==",1),("order_rate","<=",50)],[("phase","==",2)]]
    assert parse("") == [[]]

def test_static_match_and_mismatch():
    f = {"running_style": frozenset({2}), "distance_type": frozenset({3})}
    assert applicability("running_style==2&phase==2", "", f) is Tri.YES
    assert applicability("running_style==1&phase==2", "", f) is Tri.NO
    assert applicability("distance_type==3@distance_type==4", "", f) is Tri.YES

def test_unknown_fact_gives_maybe():
    f = {"running_style": frozenset({2}), "rotation": None}
    assert applicability("rotation==1&running_style==2", "", f) is Tri.MAYBE

def test_set_facts_any_of():
    f = {"distance_type": frozenset({3, 4})}
    assert applicability("distance_type==4", "", f) is Tri.YES
    assert applicability("distance_type!=3", "", f) is Tri.YES
    assert applicability("distance_type==1", "", f) is Tri.NO

def test_precondition_is_anded():
    f = {"running_style": frozenset({2})}
    assert applicability("phase==2", "running_style==1", f) is Tri.NO
```

- [ ] **Step 2: Run** `pytest tests/logic/test_conditions.py -v` — Expected: FAIL (module not found)
- [ ] **Step 3: Implement `parse` and `applicability` in `src/umahelper/logic/conditions.py`.** Внутри И-списка: факт отсутствует в `facts` или переменная не статическая → клауза игнорируется. Факт `None` → MAYBE. Множество проверяется через `any(op(v, value) for v in set)`. ИЛИ-список берёт максимум по `Tri`. Precondition — то же самое, итог = `min(cond, pre)`.
- [ ] **Step 4: Run** `pytest -v` — Expected: PASS. Также `ci.yml`: ubuntu-latest, python 3.12, `apt-get install -y tesseract-ocr`, `pip install -e .[dev]`, `pytest`.
- [ ] **Step 5: Commit** `git commit -m "feat: project skeleton and skill condition parsing"`

---

### Task 2: Данные GameTora: загрузка, нормализация, ежедневный конвейер

**Files:**
- Create: `src/umahelper/data/__init__.py`, `src/umahelper/data/schema.py`, `src/umahelper/data/gametora.py`, `src/umahelper/data/wiki_eval.py`, `tools/build_data.py`, `.github/workflows/data.yml`
- Test: `tests/data/test_gametora.py`, fixtures `tests/fixtures/gametora/{skills,character-cards,characters,racetracks,cm}.json`

**Interfaces:**
- Produces (`schema.py`, все `@dataclass(frozen=True)`):
  - `Effect(type: int, value: int)`
  - `CondGroup(condition: str, precondition: str, base_time: int, effects: tuple[Effect, ...])`
  - `Skill(id: int, name: str, desc: str, rarity: int, cost: int, eval_points: int | None, groups: tuple[CondGroup, ...], upgrade_of: int | None, is_negative: bool, is_inherited_unique: bool)`
  - `Uma(card_id: int, name: str, title: str, unique_skill_id: int | None, aptitudes: dict[str, str])` — ключи `turf dirt sprint mile medium long front pace late end`, значения `"S".."G"`
  - `Track(track_id: int, name: str, distance: int, surface: int, rotation: int, distance_type: int, is_basis: bool)`
  - `CmCup(name: str, start: str, track: Track, season: int | None, weather: int | None, ground_condition: int | None)`
  - `Dataset(version: str, skills: dict[int, Skill], umas: list[Uma], tracks: list[Track], cm: list[CmCup])` с методами `skill_by_name(name: str) -> Skill | None` и `upgrades_of(skill_id: int) -> list[Skill]`
  - `dataset_to_files(ds: Dataset) -> dict[str, Any]` (ключи `meta.json skills.json umas.json tracks.json cm.json`) и `dataset_from_files(files: dict[str, Any]) -> Dataset`
- Produces (`gametora.py`):
  - `MANIFEST_URL`, `DATA_URL = "https://gametora.com/data/umamusume/{name}.{hash}.json"`
  - `RAW_NAMES = ("skills", "characters", "character-cards", "racetracks", "en/events/champions-meeting")`
  - `fetch_raw(get_json: Callable[[str], Any]) -> dict[str, Any]`
  - `normalize(raw: dict[str, Any], eval_points: dict[str, int] | None = None) -> Dataset`
- Produces (`wiki_eval.py`): `fetch_eval_points(get_text: Callable[[str], str]) -> dict[str, int]` — разбирает таблицу `https://umamusu.wiki/List_of_Skills` (колонки Skill Names, Eval. Points); при любой ошибке возвращает `{}`.
- Produces (`tools/build_data.py`): `main(argv) -> int`, флаги `--out data/` и `--raw-out DIR`.

- [ ] **Step 1: Получить реальные данные для фикстур.** Написать `fetch_raw` и `tools/build_data.py --raw-out raw/`. `data.yml`: `schedule: cron "17 4 * * *"`, `workflow_dispatch` с входом `raw: boolean`, `push` по путям `tools/**`, `src/umahelper/data/**`; `permissions: contents: write`. Шаги: python 3.12 → `pip install -e .` → `python tools/build_data.py --out data/` → если `data/` изменилась, коммит `data: GameTora snapshot <version>` в main. Если `raw == true` — ещё и force-push `raw/` в ветку-сироту `gametora-raw` (один коммит). Запушить, запустить `gh workflow run data.yml -f raw=true`, затем `git fetch origin gametora-raw --depth 1`.
- [ ] **Step 2: Вырезать фикстуры** из `gametora-raw`. Скиллы: Corner Recovery ○/×, Swinging Maestro, Medium Corners ○/◎, Pace Chaser Corners ○/◎, Iron Will, Lay Low, Past My Limits, Eyes on the Goal, Beeline Burst, Straightaway Adept, Standard Distance ○/◎, Firm Conditions ○, Early Lead, Fast-Paced, Dominator, U=ma2, плюс уникальный скилл с `gene_version` (тот, чей `name_en` равен «Red Shift/LP1211-M»). Карта Agnes Tachyon [tach-nology], трассы Hanshin 2200 turf и Tokyo 2400 turf, два кубка CM.
- [ ] **Step 3: Write the failing tests**

```python
def test_normalize_skills(ds):
    mc = ds.skill_by_name("Medium Corners ○"); mc2 = ds.skill_by_name("Medium Corners ◎")
    assert mc2.upgrade_of == mc.id and mc.cost > 0
    sm = ds.skill_by_name("Swinging Maestro"); cr = ds.skill_by_name("Corner Recovery ○")
    assert sm.rarity == 2 and sm.upgrade_of == cr.id
    assert any(e.type == 9 and e.value > 0 for g in sm.groups for e in g.effects)
    assert ds.skill_by_name("Corner Recovery ×").is_negative
    red = [s for s in ds.skills.values() if s.name == "Red Shift/LP1211-M" and s.is_inherited_unique]
    assert red and red[0].cost > 0
    assert "running_style==1" in "".join(g.condition for g in ds.skill_by_name("Early Lead").groups)

def test_normalize_uma_and_tracks(ds):
    t = next(u for u in ds.umas if u.name == "Agnes Tachyon" and "tach" in u.title.lower())
    assert t.aptitudes["pace"] == "A" and t.aptitudes["medium"] == "A" and t.aptitudes["long"] == "B"
    assert ds.skills[t.unique_skill_id].name == "U=ma2"
    hanshin = next(tr for tr in ds.tracks if tr.name.startswith("Hanshin") and tr.distance == 2200 and tr.surface == 1)
    assert (hanshin.distance_type, hanshin.rotation, hanshin.is_basis) == (3, 1, False)
    tokyo = next(tr for tr in ds.tracks if tr.name.startswith("Tokyo") and tr.distance == 2400 and tr.surface == 1)
    assert (tokyo.rotation, tokyo.is_basis) == (2, True)
    assert ds.cm and all(c.track for c in ds.cm)

def test_roundtrip_files(ds):
    assert dataset_from_files(dataset_to_files(ds)) == ds
```

- [ ] **Step 4: Run** `pytest tests/data -v` — Expected: FAIL
- [ ] **Step 5: Implement `normalize`.** Правила:
  - Скилл попадает в базу, только если у него есть `name_en`: это имя в Global.
  - `groups` берутся из `loc.en.condition_groups`, если они есть, иначе из `condition_groups`.
  - `upgrade_of`: у золотого (`rarity == 2`) — `parent_skills[0]`. У «X ◎» — id скилла «X ○».
  - `is_negative`: имя заканчивается на « ×».
  - Каждый `gene_version` превращается в отдельный `Skill` с `is_inherited_unique=True`, именем родителя (`name_en`) и своей ценой.
  - `eval_points` берутся из словаря `wiki_eval` по имени, иначе `None`.
  - Поля карт, трасс и кубков отображаются на схему по фикстурам.
- [ ] **Step 6: Run** `pytest -v` — Expected: PASS. Запустить `tools/build_data.py --out data/` в CI и убедиться, что main получила `data/*.json` и `meta.json` с версией.
- [ ] **Step 7: Commit** `git commit -m "feat: GameTora data pipeline and normalized dataset"`

---

### Task 3: Хранилище базы: кэш, обновление, откаты

**Files:**
- Create: `src/umahelper/data/store.py`, `src/umahelper/bundled_data/` (на сборке сюда копируется `data/*.json`)
- Test: `tests/data/test_store.py`

**Interfaces:**
- Consumes: `dataset_from_files`, `dataset_to_files`, `fetch_raw`, `normalize`, `fetch_eval_points`
- Produces:
  - `REPO_RAW = "https://raw.githubusercontent.com/0delusionaL/delusionaL_Umas/main/data/"`
  - `cache_dir() -> Path` — `%LOCALAPPDATA%\UmaSkillHelper\data`, а вне Windows `~/.uma-skill-helper/data`
  - `load_dataset(*, get_json: Callable[[str], Any], cache: Path, bundled: Path, now: float, force: bool = False) -> tuple[Dataset, str]` — источник: `"cache-fresh" | "repo" | "gametora" | "cache" | "bundled"`

- [ ] **Step 1: Write the failing tests**

```python
# хелперы в тесте: write_cache(dir, files, checked_at), boom(url) всегда бросает,
# serve({url_prefix: files}) отдаёт JSON по адресу, NOW = 1_800_000_000
def test_fresh_cache_is_used_without_network(tmp_path, files):
    write_cache(tmp_path, files, checked_at=NOW - 3600)
    ds, src = load_dataset(get_json=boom, cache=tmp_path, bundled=BUNDLED, now=NOW)
    assert src == "cache-fresh" and ds.version == files["meta.json"]["version"]

def test_repo_newer_version_replaces_cache(tmp_path, files, newer_files):
    write_cache(tmp_path, files, checked_at=NOW - 90_000)
    _, src = load_dataset(get_json=serve({REPO_RAW: newer_files}), cache=tmp_path, bundled=BUNDLED, now=NOW)
    assert src == "repo"
    assert json.loads((tmp_path / "meta.json").read_text())["version"] == newer_files["meta.json"]["version"]

def test_load_falls_back_through_sources(tmp_path, files):
    write_cache(tmp_path, files, checked_at=NOW - 90_000)
    assert load_dataset(get_json=boom, cache=tmp_path, bundled=BUNDLED, now=NOW)[1] == "cache"
    assert load_dataset(get_json=boom, cache=tmp_path / "empty", bundled=BUNDLED, now=NOW)[1] == "bundled"

def test_gametora_used_when_repo_down(tmp_path, raw_fixture):
    ds, src = load_dataset(get_json=serve({"https://gametora.com/": raw_fixture}), cache=tmp_path, bundled=BUNDLED, now=NOW)
    assert src == "gametora" and ds.skill_by_name("Swinging Maestro") is not None
```

- [ ] **Step 2: Run** — FAIL
- [ ] **Step 3: Implement `load_dataset`.** Порядок источников: свежий кэш (`checked_at` младше 24 ч и не `force`) → репо (качать, только если отличается `meta.version`) → GameTora → кэш → встроенная копия. Каждый шаг завёрнут в `try`. После успешной загрузки из сети записываются файлы кэша и `checked_at`.
- [ ] **Step 4: Run** — PASS
- [ ] **Step 5: Commit** `git commit -m "feat: dataset cache with daily update and fallbacks"`

---

### Task 4: Цели, бегунья и ценность скилла

**Files:**
- Create: `src/umahelper/logic/targets.py`, `src/umahelper/logic/scoring.py`, `src/umahelper/logic/weights.json`
- Test: `tests/logic/test_scoring.py`

**Interfaces:**
- Consumes: `applicability`, `Tri`, `Facts`, `Skill`, `Track`
- Produces:
  - `class Kind(Enum): RATING; TEAM_TRIALS; CM; PARENT`
  - `Target(kind: Kind, distance_type: int | None = None, surface: int | None = None, track: Track | None = None, season: int | None = None, weather: int | None = None, ground_condition: int | None = None)`
  - `TT_DIRT = Target(Kind.TEAM_TRIALS, distance_type=2, surface=2)` (командные на грунте считаются милей)
  - `Runner(style: int, aptitudes: dict[str, str], wit: int)`
  - `facts_for(target: Target, runner: Runner) -> Facts`. Для PARENT берутся множества значений с аптитудом не ниже B.
  - `Weights` (dataclass) и `load_weights(path: Path | None = None) -> Weights`
  - `activation_chance(wit: int) -> float` = `max(1 - 90 / wit, 0.2)`; при `wit <= 0` → 0.2
  - `Score(value: float, tri: Tri, reason: str)`
  - `skill_value(skill: Skill, target: Target, runner: Runner, w: Weights) -> Score`

Веса по умолчанию (`weights.json`):
- `maybe_factor` 0.35
- `speed_unit` 1500
- `accel_unit` 2000
- `accel_mult` 1.1
- `current_speed_mult` 0.8
- `heal_unit` 150
- `heal_by_distance` {1: 0.3, 2: 0.6, 3: 1.0, 4: 1.4, null: 0.8}
- `stat_unit` 400
- `stat_mult` 0.6
- `start_value` 0.3
- `lane_value` 0.15
- `misc_value` 0.1
- `phase` {early 0.4, mid 0.7, late 1.0, default 0.6}
- `negative_removal` 0.5
- `rating_apt` {S: 1.1, A: 1.1, B: 0.9, C: 0.9, D: 0.8, E: 0.8, F: 0.8, G: 0.7}

Правила `skill_value`:
- Берётся лучшая группа условий. `tri NO` → 0. `MAYBE` → умножить на `maybe_factor`.
- Эффекты группы складываются:
  - 27: `value/speed_unit × phase × dur`
  - 21 и 22: `value/speed_unit × current_speed_mult × phase`
  - 31: `value/accel_unit × accel_mult × phase × dur`
  - 9 при `value > 0`: `value/heal_unit × heal_by_distance[dt]`
  - 1–5: `value/stat_unit × stat_mult`
  - 10 и 14: `start_value`
  - 28: `lane_value`
  - остальные: `misc_value`
- `phase`: late, если в условии есть `phase>=2`, `phase==2`, `phase==3`, `is_finalcorner==1`, `is_last_straight`, `is_lastspurt` или `remain_distance`. mid — `phase==1`. early — `phase==0`.
- `dur = clamp(base_time/30000, 0.5, 2.0)` при `base_time > 0`, иначе 1.
- Умножить на `activation_chance(wit)`, если это не зелёный скилл (все эффекты 1–5) и не собственный уникальный.
- **RATING:** ценность = `(eval_points or cost) × rating_apt[аптитуд бегуньи по требованию скилла]`. Если требований нет — ×1.0. Применимость не нужна.
- **PARENT:** 1.0 + 0.001 × eval при `tri != NO`.
- **Негативный скилл** (снятие): `negative_removal`, если `tri != NO`, иначе 0.

- [ ] **Step 1: Write the failing tests** (на `ds` из фикстур Task 2)

```python
PACE = Runner(style=2, aptitudes=TACHYON_APT, wit=600)
TT_MED = Target(Kind.TEAM_TRIALS, distance_type=3, surface=1)
def test_style_and_distance_filter(ds, w):
    assert skill_value(ds.skill_by_name("Early Lead"), TT_MED, PACE, w).value == 0
    assert skill_value(ds.skill_by_name("Medium Corners ○"), TT_MED, PACE, w).value > 0
    assert skill_value(ds.skill_by_name("Medium Corners ○"), Target(Kind.TEAM_TRIALS, distance_type=4, surface=1), PACE, w).value == 0
def test_recovery_scales_with_distance(ds, w):
    cr = ds.skill_by_name("Corner Recovery ○")
    long_ = Target(Kind.TEAM_TRIALS, distance_type=4, surface=1); sprint = Target(Kind.TEAM_TRIALS, distance_type=1, surface=1)
    assert skill_value(cr, long_, PACE, w).value > skill_value(cr, sprint, PACE, w).value
def test_gold_beats_white(ds, w):
    assert skill_value(ds.skill_by_name("Swinging Maestro"), TT_MED, PACE, w).value > skill_value(ds.skill_by_name("Corner Recovery ○"), TT_MED, PACE, w).value
def test_activation_chance():
    assert activation_chance(600) == pytest.approx(0.85); assert activation_chance(300) == pytest.approx(0.7); assert activation_chance(100) == 0.2
def test_cm_track_conditions(ds, w, tokyo_2400):
    cm = Target(Kind.CM, track=tokyo_2400, season=1, weather=1, ground_condition=1)
    firm = ds.skill_by_name("Firm Conditions ○")
    assert skill_value(firm, cm, PACE, w).tri is Tri.YES
    assert skill_value(firm, TT_MED, PACE, w).tri is Tri.MAYBE
def test_rating_uses_eval_and_aptitude(ds, w):
    s = next(s for s in ds.skills.values()
             if s.rarity == 1 and not s.is_negative and "distance_type==4" in s.groups[0].condition)
    expected = (s.eval_points or s.cost) * 0.9          # Long B у Тахион
    assert skill_value(s, Target(Kind.RATING), PACE, w).value == pytest.approx(expected)
```

- [ ] **Step 2: Run** — FAIL
- [ ] **Step 3: Implement** `targets.py` и `scoring.py` с весами из `weights.json` (файл кладётся в пакет как package data).
- [ ] **Step 4: Run** — PASS
- [ ] **Step 5: Commit** `git commit -m "feat: targets and rule-based skill value"`

---

### Task 5: Группы предложений и рюкзак

**Files:**
- Create: `src/umahelper/logic/optimizer.py`
- Test: `tests/logic/test_optimizer.py`

**Interfaces:**
- Consumes: `Skill`, `Dataset`; `Score` из Task 4; `ShopRow` из Task 7 (здесь достаточно его полей `name`, `skill_id`, `price`, `obtained`, `index`; в тестах строки строятся напрямую)
- Produces:
  - `Option(taps: tuple[str, ...], price: int, value: float, reason: str)` — `taps` — имена строк, на «+» которых жать по порядку; `reason` — из `Score.reason`
  - `OfferGroup(key: str, options: tuple[Option, ...])` — варианты взаимоисключающие, «ничего» подразумевается
  - `Plan(chosen: tuple[Option, ...], total_price: int, total_value: float, budget: int)`
  - `build_groups(rows: Sequence[ShopRow], ds: Dataset, value_of: Callable[[Skill], Score], *, additive_upgrades: bool = False) -> list[OfferGroup]` — для цели RATING `additive_upgrades=True`
  - `optimize(groups: Sequence[OfferGroup], budget: int) -> Plan` — точное ДП по цене

Правила `build_groups`:
- Купленные (`obtained`) строки и строки без `skill_id` или цены не предлагаются.
- Видны и белый, и его золотой: варианты `{белый}` и `{золотой}`. Цена золотого — как на экране, в неё уже входит белый. Ценность золотого = `value(gold)`, а при `additive_upgrades` — `value(gold) + value(white)`.
- Виден «X ○», а в базе есть «X ◎»: варианты `{○}` и `{○, ◎}`. Цена ◎ оценивается как `round(cost(◎) × price(○) / cost(○))`. Ценность пары = `value(◎)`, а при `additive_upgrades` — `value(○) + value(◎)`.
- Виден только «X ◎» (○ уже куплен): одиночный вариант.
- Строка негативного скилла («×»): одиночный вариант снятия со своей ценностью из `value_of`.

- [ ] **Step 1: Write the failing tests**

```python
def test_real_shop_1912():  # магазин 28.11 (цены с экрана)
    rows = shop_rows([("Past My Limits",380),("Eyes on the Goal",200),("Medium Corners ○",90),("Medium Straightaways ○",90),
                      ("Preferred Position",162),("Iron Will",304),("Lay Low",160),("Beeline Burst",323),("Straightaway Adept",170),
                      ("Standard Distance ○",72),("Firm Conditions ○",54),("Red Shift/LP1211-M",160),("Early Lead",72)])
    plan = optimize(build_groups(rows, ds, value_of), 1912)
    taps = [t for o in plan.chosen for t in o.taps]
    assert plan.total_price <= 1912
    assert not ({"Iron Will","Lay Low"} <= set(taps))          # золотой уже включает белый
    assert "Early Lead" not in taps                            # чужой стиль
    assert taps.index("Medium Corners ○") < taps.index("Medium Corners ◎") if "Medium Corners ◎" in taps else True
def test_budget_zero_buys_nothing(): assert optimize(groups, 0).chosen == ()
def test_dp_is_optimal_small():  # 3 группы, перебор совпадает с ДП
```

- [ ] **Step 2: Run** — FAIL
- [ ] **Step 3: Implement.** ДП: `best[c]` — лучшая ценность при цене ≤ c. По группам, внутри группы — варианты. Восстановление через таблицу выбора. При равной ценности выбирается то, что дешевле.
- [ ] **Step 4: Run** — PASS
- [ ] **Step 5: Commit** `git commit -m "feat: shop offer groups and knapsack optimizer"`

---

### Task 6: Рамка, OCR и определение экрана

**Files:**
- Create: `src/umahelper/vision/{__init__,frame,ocr,screens}.py`
- Fixtures: `tests/fixtures/screens/` — снимки сессии 28.11 (`learn_top_1917.jpg`, `training_log_1912.jpg`, `complete_career.jpg`, `final_confirmation.jpg`, `choose_skills.jpg`, `learn_confirm.jpg`, `skills_learned.jpg`, `sparks.jpg`)
- Test: `tests/vision/test_frame_screens.py`

**Interfaces:**
- Produces:
  - `REF_W, REF_H = 1456, 819`
  - `Frame(image: PIL.Image.Image)` со свойством `scale: float` и методами `crop_ref(box: tuple[int, int, int, int]) -> Image`, `to_px(x: float, y: float) -> tuple[int, int]`
  - `check_aspect(w: int, h: int) -> bool` — `|w/h − 1456/819| ≤ 0.02`
  - `Word(text: str, x: int, y: int, w: int, h: int, conf: float)` — координаты в рамке
  - `read_words(frame: Frame, box) -> list[Word]` — upscale ×3, оттенки серого, `psm 6`
  - `read_text(frame: Frame, box) -> str`
  - `read_int(frame: Frame, box) -> int | None`
  - `class ScreenId(Enum): LEARN; COMPLETE_CAREER; TRAINING_LOG; FINAL_CONFIRMATION; CHOOSE_SKILLS; LEARN_CONFIRM; SKILLS_LEARNED; UNKNOWN`
  - `detect_screen(frame: Frame) -> ScreenId`

Ключевые фразы и области (рамка 1456×819):
- «Learn» в (112, 0, 300, 25) вместе с «Skill Points» в (365, 255, 628, 283) → LEARN
- «Complete Career» в (112, 0, 360, 25) → COMPLETE_CAREER
- «Training Log» в (112, 0, 726, 80) → TRAINING_LOG
- «Final Confirmation» в (195, 20, 645, 60) → FINAL_CONFIRMATION
- «Choose Skills» в (195, 20, 645, 60) → CHOOSE_SKILLS
- «Learn the above skills?» в (195, 680, 645, 720) → LEARN_CONFIRM
- «Skills Learned» в (195, 245, 645, 285) → SKILLS_LEARNED
- всё остальное (в том числе «Sparks») → UNKNOWN

- [ ] **Step 1: Write the failing tests**

```python
def test_frame_scales_and_rejects_bad_aspect():
    f = Frame(Image.new("RGB", (2560, 1440))); assert f.to_px(1456, 819) == (2560, 1440); assert f.to_px(728, 409.5) == (1280, 720)
    assert check_aspect(1920, 1080) and not check_aspect(1600, 1200)
@pytest.mark.parametrize("name,expected", [("learn_top_1917.jpg", ScreenId.LEARN), ("training_log_1912.jpg", ScreenId.TRAINING_LOG),
    ("complete_career.jpg", ScreenId.COMPLETE_CAREER), ("final_confirmation.jpg", ScreenId.FINAL_CONFIRMATION),
    ("choose_skills.jpg", ScreenId.CHOOSE_SKILLS), ("learn_confirm.jpg", ScreenId.LEARN_CONFIRM),
    ("skills_learned.jpg", ScreenId.SKILLS_LEARNED), ("sparks.jpg", ScreenId.UNKNOWN)])
def test_detect_screen(name, expected): assert detect_screen(load(name)) is expected
```

- [ ] **Step 2: Run** — FAIL
- [ ] **Step 3: Implement.** Снимки меньшего масштаба (873 px) переводятся в рамку через `scale`. OCR-текст сравнивается без учёта регистра и пробелов.
- [ ] **Step 4: Run** — PASS
- [ ] **Step 5: Commit** `git commit -m "feat: reference frame, OCR helpers and screen detection"`

---

### Task 7: Чтение магазина, очков и статов

**Files:**
- Create: `src/umahelper/vision/{matching,shop,stats,choose_skills}.py`
- Fixtures (добавить): `learn_standard_distance.jpg` (магазин со Standard Distance ◎ за 88), `final_confirmation_slots.jpg` (три приоритетных слота и Add Skills)
- Test: `tests/vision/test_shop_stats.py`

**Interfaces:**
- Consumes: `Frame`, `read_words`, `read_int`, `Dataset`
- Produces:
  - `best_match(text: str, candidates: Sequence[str], cutoff: float = 0.86) -> str | None` — `difflib` по нормализованным строкам (casefold, без пунктуации, кроме ○◎×)
  - `match_skill(name_text: str, desc_text: str, ds: Dataset) -> Skill | None` — сначала имя без значка, потом выбор между ○, ◎ и × по описанию
  - `ShopRow(index: int, name: str, skill_id: int | None, price: int | None, obtained: bool, plus_ref: tuple[int, int] | None, y_ref: int)`
  - `LIST_BOX = (205, 305, 630, 655)`, `PLUS_X = 605`, `SP_BOX = (365, 255, 628, 283)`
  - `parse_shop(frame: Frame, ds: Dataset) -> list[ShopRow]` — только строки, у которых целиком видна строка цены
  - `read_skill_points(frame: Frame) -> int | None`
  - `CareerStats(speed: int, stamina: int, power: int, guts: int, wit: int, skill_points: int | None)`
  - `read_training_log(frame: Frame) -> CareerStats | None` — ячейки ряда статов (205..635, 340..372)
  - `read_trainee(frame: Frame) -> str | None` — строка вида «[tach-nology] Agnes Tachyon» на Training Log или Final Confirmation
  - `parse_choose_skills(frame: Frame, ds: Dataset) -> list[tuple[str, tuple[int, int]]]` — имя и координата радиокнопки (x≈230)
  - `find_add_skills(frame: Frame) -> tuple[int, int] | None` — центр кнопки «Add Skills» в панели Final Confirmation
  - `read_slots(frame: Frame, ds: Dataset) -> list[str]` — имена уже выбранных приоритетных скиллов

- [ ] **Step 1: Write the failing tests**

```python
def test_parse_shop_top(ds):
    rows = parse_shop(load("learn_top_1917.jpg"), ds)
    names = [r.name for r in rows]
    assert names[:3] == ["U=ma2", "Operation Cacao", "THE MOE AAAA Thanks for My Life"]
    assert rows[0].obtained and rows[1].price == 160 and rows[2].price == 180
    assert rows[1].plus_ref[0] == pytest.approx(605, abs=6)
    assert read_skill_points(load("learn_top_1917.jpg")) == 1917
def test_double_circle_by_description(ds):
    rows = parse_shop(load("learn_standard_distance.jpg"), ds)   # Standard Distance ◎ 88, Red Shift Obtained
    assert any(r.name == "Standard Distance ◎" and r.price == 88 for r in rows)
def test_unknown_row_has_no_skill_id(ds): ...  # строка с испорченным именем → skill_id None
def test_training_log_stats():
    s = read_training_log(load("training_log_1912.jpg"))
    assert (s.speed, s.stamina, s.power, s.guts, s.wit, s.skill_points) == (1063, 539, 753, 582, 610, 1912)
    assert "Agnes Tachyon" in read_trainee(load("training_log_1912.jpg"))
def test_priority_panel_reads_slots_and_add_button(ds):
    f = load("final_confirmation_slots.jpg")   # 3 слота, ниже кнопка Add Skills
    assert read_slots(f, ds) == ["Straightaway Recovery", "Fast-Paced", "Corner Recovery ○"]
    assert find_add_skills(f) is not None
```

- [ ] **Step 2: Run** — FAIL
- [ ] **Step 3: Implement.**
  - Строки ищутся по словам OCR внутри `LIST_BOX`. Строка имени — жирная строка в колонке x 270–500, которая уверенно сопоставилась с базой.
  - Цена — число в x 535–595 на 10–60 единиц ниже имени.
  - Метка «Obtained» в этой полосе → `obtained=True`.
  - `plus_ref = (PLUS_X, y цены)`.
- [ ] **Step 4: Run** — PASS
- [ ] **Step 5: Commit** `git commit -m "feat: shop, skill points and training log readers"`

---

### Task 8: Ввод в игру: протокол, подделка, Windows

**Files:**
- Create: `src/umahelper/game/{__init__,io_base,fake,win}.py`
- Test: `tests/game/test_io.py`

**Interfaces:**
- Produces (`io_base.py`):
  - `class GameIO(Protocol)` с методами:
    - `capture(self) -> Frame`
    - `tap(self, x: float, y: float) -> None`
    - `swipe(self, x: float, y1: float, y2: float, duration: float = 0.35) -> None`
    - `type_text(self, text: str) -> None`
    - `key(self, vk: int) -> None`
    - `is_foreground(self) -> bool`
    - `abort_requested(self) -> bool`
    - `sleep(self, s: float) -> None`
  - `class Aborted(Exception)` — нажата F12
  - `class SafetyStop(Exception)` — сообщение по-русски
  - `SWIPE_UP = (400, 640, 330)`, `SWIPE_DOWN = (400, 330, 640)`
- Produces (`fake.py`): `FakeGameIO(frames: Callable[[list[tuple]], Frame], foreground: bool = True, abort_after: int | None = None, on_action: Callable[[tuple], None] | None = None)` с полем `actions: list[tuple]`. Действия записываются как `("tap", x, y)`, `("swipe", x, y1, y2)`, `("type", text)`, `("key", vk)`. Кадр выдаётся как функция от истории действий, `on_action` вызывается после каждого действия.
- Produces (`win.py`):
  - `WinGameIO(exe_name: str = "umamusumeprettyderby.exe")`
  - `tap_events(px: int, py: int, vw: int, vh: int) -> list[MouseEvent]` — чистая функция: absolute move → down → move (px+1) → up, координаты нормализованы в 0..65535 по виртуальному экрану
  - `find_window(exe_name: str) -> int | None`

- [ ] **Step 1: Write the failing tests**

```python
def test_tap_events_sequence():
    ev = tap_events(100, 200, 1920, 1080)
    assert [e.kind for e in ev] == ["move", "down", "move", "up"]
    assert ev[2].x > ev[0].x
def test_fake_records_and_aborts():
    io = FakeGameIO(lambda acts: blank, abort_after=1); io.tap(1, 2)
    assert io.actions == [("tap", 1, 2)] and io.abort_requested()
```

- [ ] **Step 2: Run** — FAIL
- [ ] **Step 3: Implement.**
  - `win.py` через `ctypes`: `SetProcessDpiAwareness(2)`, поиск окна (`EnumWindows` + `QueryFullProcessImageNameW`), `GetClientRect` + `ClientToScreen`, снимок через `mss`, `SendInput` (`MOUSEINPUT` и `KEYBDINPUT` с `KEYEVENTF_UNICODE`), `GetForegroundWindow`, F12 через `GetAsyncKeyState(0x7B) & 0x8000`.
  - Перед `tap` и `swipe` `win.py` проверяет `check_aspect`.
  - `mss` импортируется внутри `capture`, чтобы тесты шли на Linux.
- [ ] **Step 4: Run** — PASS
- [ ] **Step 5: Commit** `git commit -m "feat: GameIO protocol, fake and Windows implementation"`

---

### Task 9: Сценарий «После забега»

**Files:**
- Create: `src/umahelper/flows/{__init__,common,post_run}.py`
- Test: `tests/flows/test_post_run.py` (на `FakeGameIO` с поддельным «магазином», который отдаёт кадры через подменённые `parse_shop`, `detect_screen` и `read_skill_points`)

**Interfaces:**
- Consumes: `GameIO`, `detect_screen`, `parse_shop`, `read_skill_points`, `build_groups`, `optimize`, `skill_value`
- Produces (`common.py`):
  - `ensure_screen(io: GameIO, expected: ScreenId, timeout: float = 6.0) -> Frame` — ждёт экран, иначе `SafetyStop`
  - `safe_tap(io: GameIO, x: float, y: float, expected: ScreenId) -> None` — проверяет F12 (`Aborted`), активность окна и экран, потом нажимает
- Produces (`post_run.py`):
  - `ScanResult(rows: list[ShopRow], skill_points: int)`
  - `scan_shop(io: GameIO, ds: Dataset, max_swipes: int = 40) -> ScanResult` — копит строки по имени. Остановка — после 2 свайпов подряд без новых имён. Потом свайпает вниз до повторения первой строки.
  - `plan_purchase(scan: ScanResult, ds: Dataset, target: Target, runner: Runner, w: Weights) -> Plan` — `build_groups(..., additive_upgrades=target.kind is Kind.RATING)`, затем `optimize(groups, scan.skill_points)`
  - `apply_plan(io: GameIO, ds: Dataset, plan: Plan, *, dry_run: bool = False, log: Callable[[str], None] = print) -> int` — возвращает остаток очков

Шаги `apply_plan`:
1. Пока план не выполнен: разобрать видимые строки. Для каждой видимой строки из `taps`, которая ещё не нажата:
   - цена на экране не больше остатка → `safe_tap` по «+», пауза 1.2 с, прочитать очки;
   - очки уменьшились не на цену строки (±1) → `safe_tap` Reset (585, 690) и `SafetyStop("Очки изменились не так, как ожидалось…")`.
2. Если на странице сделано всё возможное, свайп вверх. Конец списка достигнут, а что-то не найдено → записать в лог и продолжить.
3. В конце нажать Confirm (418, 690) → дождаться LEARN_CONFIRM → Learn (520, 755) → SKILLS_LEARNED → Close (418, 533) → LEARN.

При `dry_run` нажатия не делаются, только лог. Для «X ◎» после «X ○» используется цена, прочитанная с экрана в момент нажатия. При любом `SafetyStop` последний кадр сохраняется локально в `cache_dir().parent / "debug"`.

Тестовая обвязка `tests/flows/fake_shop.py`:
- `FakeShop(pages: list[list[tuple[str, int]]], sp: int, charge: dict[str, int] | None = None)` хранит видимую страницу, очки, купленное (`bought`), счётчик `swipes_up`, историю экранов (`screen_history`) и экран (LEARN → LEARN_CONFIRM → SKILLS_LEARNED → LEARN).
- `install(monkeypatch, shop, foreground=True) -> FakeGameIO` подменяет в `post_run` функции `parse_shop`, `detect_screen` и `read_skill_points` чтением состояния `shop`. Нажатия передаются в `shop` через `on_action`.
- `ds_abcd` — крошечный `Dataset` со скиллами A–D. `plan_of(names)` — `Plan` из одиночных вариантов.

- [ ] **Step 1: Write the failing tests**

```python
def test_scan_stops_when_list_stops_growing(monkeypatch):
    shop = FakeShop(pages=[[("A", 100), ("B", 100)], [("C", 100)], [("D", 100)]], sp=1000)
    scan = scan_shop(install(monkeypatch, shop), ds_abcd, max_swipes=40)
    assert [r.name for r in scan.rows] == ["A", "B", "C", "D"] and scan.skill_points == 1000
    assert shop.swipes_up == 4                     # 3 страницы + 2 пустых свайпа − 1

def test_apply_buys_plan_and_confirms(monkeypatch):
    shop = FakeShop(pages=[[("A", 100), ("B", 150)], [("C", 200)]], sp=500)
    left = apply_plan(install(monkeypatch, shop), ds_abcd, plan_of(["A", "C"]), log=lambda s: None)
    assert left == 200 and shop.bought == ["A", "C"]
    assert shop.screen_history[-3:] == [ScreenId.LEARN_CONFIRM, ScreenId.SKILLS_LEARNED, ScreenId.LEARN]

def test_apply_aborts_and_resets_on_sp_mismatch(monkeypatch):
    shop = FakeShop(pages=[[("A", 160)]], sp=500, charge={"A": 200})
    io = install(monkeypatch, shop)
    with pytest.raises(SafetyStop):
        apply_plan(io, ds_abcd, plan_of(["A"]))
    assert io.actions[-1] == ("tap", 585, 690)

def test_apply_stops_when_not_foreground(monkeypatch):
    io = install(monkeypatch, FakeShop(pages=[[("A", 100)]], sp=500), foreground=False)
    with pytest.raises(SafetyStop):
        apply_plan(io, ds_abcd, plan_of(["A"]))
    assert not [a for a in io.actions if a[0] == "tap"]

def test_never_taps_on_complete_career(monkeypatch):
    shop = FakeShop(pages=[[("A", 100)]], sp=500); shop.screen = ScreenId.COMPLETE_CAREER
    io = install(monkeypatch, shop)
    with pytest.raises(SafetyStop):
        apply_plan(io, ds_abcd, plan_of(["A"]))
    assert not [a for a in io.actions if a[0] == "tap"]

def test_dry_run_has_no_taps(monkeypatch):
    io = install(monkeypatch, FakeShop(pages=[[("A", 100)]], sp=500))
    apply_plan(io, ds_abcd, plan_of(["A"]), dry_run=True, log=lambda s: None)
    assert not [a for a in io.actions if a[0] == "tap"]
```

- [ ] **Step 2: Run** — FAIL
- [ ] **Step 3: Implement** по шагам выше.
- [ ] **Step 4: Run** — PASS
- [ ] **Step 5: Commit** `git commit -m "feat: post-run scan, plan and verified purchase"`

---

### Task 10: Сценарий «Перед забегом»

**Files:**
- Create: `src/umahelper/logic/priority.py`, `src/umahelper/flows/pre_run.py`
- Test: `tests/flows/test_pre_run.py`, `tests/logic/test_priority.py`

**Interfaces:**
- Consumes: `parse_choose_skills`, `find_add_skills`, `read_slots`, `skill_value`, `safe_tap`, `ensure_screen`
- Produces:
  - `choose_priority(candidates: Sequence[Skill], target: Target, runner: Runner, w: Weights, slots: int = 10) -> list[Skill]` — сортировка по `value × (1 + cost/1000)`: подсказки дороже дают больше экономии. Нулевые ценности отбрасываются, из пары ○/◎ берётся одно.
  - `scan_priority_candidates(io: GameIO, ds: Dataset) -> list[Skill]` — нажать Independent Training (528, 137), найти «Add Skills» через OCR (при необходимости свайп панели), открыть его, прочитать весь список свайпами, нажать Cancel (318, 755)
  - `apply_priority(io: GameIO, chosen: Sequence[Skill], *, dry_run: bool = False, log=print) -> int` — для каждого: Add Skills → поле поиска (365, 693) → Ctrl+A → ввести имя → Enter → первая радиокнопка (230, 101) → Confirm (520, 755) → проверить, что имя появилось в слотах. Останавливается, когда «Add Skills» больше нет. Уже заполненные слоты не трогает. Возвращает число добавленных.

- [ ] **Step 1: Write the failing tests**

```python
def test_choose_priority_filters_and_orders(ds, w):
    cands = [ds.skill_by_name(n) for n in ("Early Lead","Swinging Maestro","Corner Recovery ○","Medium Corners ○","Medium Corners ◎")]
    got = [s.name for s in choose_priority(cands, TT_MED, PACE, w, slots=3)]
    assert "Early Lead" not in got and got[0] == "Swinging Maestro"
    assert not {"Medium Corners ○","Medium Corners ◎"} <= set(got)
# FakePriorityPanel(slots_free: int) в tests/flows/fake_panel.py: экраны FINAL_CONFIRMATION ↔ CHOOSE_SKILLS,
# слоты (slots), флаг start_pressed; install_panel(monkeypatch, panel) подменяет в pre_run
# detect_screen, find_add_skills, read_slots, parse_choose_skills
def test_apply_priority_types_and_confirms(monkeypatch):
    panel = FakePriorityPanel(slots_free=2); io = install_panel(monkeypatch, panel)
    n = apply_priority(io, [ds.skill_by_name("Swinging Maestro"), ds.skill_by_name("Medium Corners ○")], log=lambda s: None)
    assert n == 2 and panel.slots == ["Swinging Maestro", "Medium Corners ○"]
    assert ("type", "Swinging Maestro") in io.actions and not panel.start_pressed

def test_stops_when_no_add_button(monkeypatch):
    panel = FakePriorityPanel(slots_free=1); io = install_panel(monkeypatch, panel)
    assert apply_priority(io, [ds.skill_by_name("Swinging Maestro"), ds.skill_by_name("Medium Corners ○")], log=lambda s: None) == 1
```

- [ ] **Step 2: Run** — FAIL
- [ ] **Step 3: Implement**
- [ ] **Step 4: Run** — PASS
- [ ] **Step 5: Commit** `git commit -m "feat: pre-run priority skills selection and filling"`

---

### Task 11: Окно программы на русском

**Files:**
- Create: `src/umahelper/ui/{__init__,texts,viewmodel,main_window}.py`, `src/umahelper/app.py`
- Test: `tests/ui/test_viewmodel.py` (Tk не нужен)

**Interfaces:**
- Consumes: `load_dataset`, `Target`/`Kind`/`TT_DIRT`, `Runner`, `scan_shop`, `plan_purchase`, `apply_plan`, `scan_priority_candidates`, `choose_priority`, `apply_priority`, `read_training_log`, `read_trainee`, `WinGameIO`
- Produces (`texts.py`):
  - `KIND_LABELS = {Kind.RATING: "Рейтинг карьеры", Kind.TEAM_TRIALS: "Командные гонки", Kind.CM: "Champions Meeting", Kind.PARENT: "Родитель (наследие)"}`
  - `DIST_LABELS = {"Спринт": 1, "Миля": 2, "Средняя": 3, "Длинная": 4, "Грунт (Dirt)": "dirt"}`
  - `STYLE_LABELS = {"Лидер (Front)": 1, "Преследователь (Pace)": 2, "Догоняющий (Late)": 3, "Замыкающий (End)": 4}`
- Produces (`viewmodel.py`):
  - `target_from_form(kind: Kind, dist_label: str | None, cup_index: int | None, ds: Dataset) -> Target`
  - `default_style(uma: Uma) -> int` — лучший аптитуд стиля; при равенстве порядок Pace, Front, Late, End
  - `find_uma(trainee_text: str, ds: Dataset) -> Uma | None`
  - `runner_from(uma: Uma, style: int, stats: CareerStats | None) -> Runner` — Wit со статов, без них 600
  - `plan_lines(plan: Plan) -> list[str]` — строки вида «Swinging Maestro — 285 очк. — <reason>» и итог «Итого: 1833 из 1912, останется 79»
  - `current_cup_index(ds: Dataset, today: str) -> int | None`
- `main_window.py` содержит:
  - выбор умы (автоопределение кнопкой «Определить с экрана» и список);
  - цель и её параметры: дистанция или кубок CM, стиль;
  - кнопки «Перед забегом» и «После забега», «Посчитать план», «Применить»;
  - галочки «Применять сразу» и «Пробный прогон (без нажатий)»;
  - кнопку «Обновить базу», поле лога, строку «F12 — остановить».

  Сценарии запускаются в отдельном потоке, лог передаётся через `queue`.

- [ ] **Step 1: Write the failing tests**

```python
def test_target_from_form(ds):
    assert target_from_form(Kind.TEAM_TRIALS, "Средняя", None, ds) == Target(Kind.TEAM_TRIALS, distance_type=3, surface=1)
    assert target_from_form(Kind.TEAM_TRIALS, "Грунт (Dirt)", None, ds) == TT_DIRT
    cm = target_from_form(Kind.CM, None, 0, ds); assert cm.kind is Kind.CM and cm.track is not None
def test_default_style_tachyon(ds): assert default_style(tachyon(ds)) == 2
def test_find_uma(ds): assert find_uma("[tach-nology] Agnes Tachyon", ds).name == "Agnes Tachyon"
def test_plan_lines_total(): assert plan_lines(plan_1833)[-1] == "Итого: 1833 из 1912, останется 79"
```

- [ ] **Step 2: Run** — FAIL
- [ ] **Step 3: Implement** `viewmodel.py`, затем тонкий `main_window.py` и `app.py`.
- [ ] **Step 4: Run** — PASS
- [ ] **Step 5: Commit** `git commit -m "feat: Russian UI and app entry point"`

---

### Task 12: Сборка .exe, релизы, проверка обновлений, README

**Files:**
- Create: `packaging/uma_helper.spec`, `.github/workflows/release.yml`, `src/umahelper/update.py`, `README.md`
- Test: `tests/test_update.py`

**Interfaces:**
- Produces:
  - `RELEASES_API = "https://api.github.com/repos/0delusionaL/delusionaL_Umas/releases/latest"`
  - `is_newer(remote_tag: str, local: str) -> bool`
  - `check_update(get_json) -> tuple[str, str] | None` — `(tag, html_url)`
  - `tesseract_path() -> str | None` — в собранной версии `<папка exe>/tesseract/tesseract.exe`

- [ ] **Step 1: Write the failing tests**

```python
def test_is_newer():
    assert is_newer("v0.2.0", "0.1.9") and not is_newer("v0.1.0", "0.1.0") and not is_newer("garbage", "0.1.0")
```

- [ ] **Step 2: Run** — FAIL
- [ ] **Step 3: Implement.**
  - `release.yml`: по тегу `v*` на windows-latest:
    - `choco install tesseract -y`;
    - `pip install . pyinstaller`;
    - скопировать `data/*.json` в `src/umahelper/bundled_data/`;
    - `pyinstaller packaging/uma_helper.spec`;
    - скопировать `C:\Program Files\Tesseract-OCR` в `dist/UmaSkillHelper/tesseract`;
    - запаковать в `UmaSkillHelper-<tag>.zip`;
    - `gh release create`.
  - При старте программа сообщает о новой версии и даёт кнопку «Открыть страницу».
  - README на русском: что делает, как запускать, F12, риски по правилам игры.
- [ ] **Step 4: Run** `pytest -v` — PASS. Поставить тег `v0.1.0` и убедиться, что релиз с zip появился.
- [ ] **Step 5: Commit** `git commit -m "build: Windows release pipeline, update check, README"`

---

### Task 13: Живая проверка на ПК

- [ ] **Step 1:** Пользователь скачивает zip из релиза и распаковывает.
- [ ] **Step 2:** «Перед забегом» в режиме «Пробный прогон» на экране Final Confirmation (Independent Training). Проверить в логе: тренируемая определилась, список кандидатов прочитан, план разумный.
- [ ] **Step 3:** «Перед забегом» по-настоящему. В слотах появились выбранные скиллы, Start! не нажат.
- [ ] **Step 4:** После завершения забега: «После забега» в пробном прогоне, потом по-настоящему. Очки потрачены по плану, экран Complete Career не тронут.
- [ ] **Step 5:** Ошибки из этой проверки становятся тестами с фикстурами новых снимков. Новый тег.
