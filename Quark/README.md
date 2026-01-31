# Quark Microstructure Dashboard

<div align="center">

[![TradingView](https://img.shields.io/badge/Platform-TradingView-2962FF?logo=tradingview)](https://www.tradingview.com)
[![Pine Script](https://img.shields.io/badge/Language-Pine%20Script%20v5-4CAF50)](https://www.tradingview.com/pine-script-docs/en/v5/)

**[English](#english) | [中文](#中文) | [日本語](#日本語) | [한국어](#한국어) | [Русский](#русский) | [Deutsch](#deutsch) | [Türkçe](#türkçe)**

</div>

---

<a name="english"></a>
## 🇺🇸 English

### The "Traffic Radar" for Your Trading System

Quark is a **market microstructure analysis tool** designed specifically for high-frequency execution decisions. It monitors real-time liquidity conditions and predicts slippage costs before you place an order.

### Core Components

#### A. Bar Chart (Slippage Cost)
- **Meaning**: If you market order your set amount (e.g., $100k), how many **bps** (basis points) will you lose?
- **Reading**:
  - **Short bars**: Low cost, good liquidity, safe to trade
  - **Sudden spike**: Cost surging. Order book is thinning. **Danger zone.**

#### B. White Line (Real-time Gamma)
- **Meaning**: Current market microstructure stress level
- **Reading**:
  - **Flat**: Market sentiment stable
  - **Sudden spike**: Market makers withdrawing, panic building. **Early warning before price drops.**

#### C. Gray Line (Base Gamma)
- **Meaning**: "Normal state" for the asset (BTC=1.84, ETH=2.28)
- **Reading**: White line near gray = normal. White line far above = anomaly.

### Traffic Light System

| Mode | Visual | State | Action |
|------|--------|-------|--------|
| 🟢 **Green** | No/weak green background, Gamma stable | **Liquidity abundant** | Full speed. Market orders OK. 100% capacity. |
| 🟡 **Yellow** | Orange bars, Gamma deviating | **Liquidity thinning** | No market orders. Use limit orders only. Reduce position size by 50%. |
| 🔴 **Red** | **Red background**, tall red bars, Gamma spike | **Liquidity crisis / Crash in progress** | **STOP!** Do not trade. Cancel all pending orders. |

### Real-World Scenarios

**Scenario A: Healthy Pump**
- Price: Big green candle
- Quark: Bars slightly higher but background still **green/yellow**. Gamma stable.
- **Verdict**: Real money pushing. **Safe to chase.**

**Scenario B: Bear Trap / Fake Drop**
- Price: Rapid decline
- Quark: **Background NOT red**, Gamma stable
- **Verdict**: Price down but liquidity intact. Retail selling or wash trading. **Best dip-buying opportunity.**

**Scenario C: Liquidity Void (MOST DANGEROUS)**
- Price: Small drop or sideways
- Quark: **Gamma line shoots up 90° vertically**, background turns **RED**
- **Verdict**: **RUN!** Bids have vanished. Next 1-5 minutes, any large sell order will cause 5-10% flash crash.
- *Quark's most valuable moment: It predicts the crash.*

### Dashboard Table

| Field | Meaning |
|-------|---------|
| **Quark Status** | Current state (GREEN/YELLOW/RED) |
| **Base Gamma** | Theoretical baseline (BTC 1.84) |
| **Real-time Gamma** | Current market stress. 3x Base = extreme irrationality |
| **Est. Cost (100k)** | Most practical number: 5 bps = $50 slippage. 50 bps = $500. **Too expensive, abort.** |

### Timeframe Requirements

**⚠️ CRITICAL: Use ONLY on 1-minute charts**

- **1m (Gold Standard)**: Only calibrated timeframe. Liquidity voids last 2-5 minutes. Higher timeframes average them out.
- **5m (Acceptable compromise)**: Trend direction still valid, but thresholds need adjustment.
- **1H+ (ABSOLUTELY FORBIDDEN)**: Mathematical distortion. Volume is 60x larger, making slippage appear artificially low. Always green = misleading.

### Workflow

Use **dual-window layout**:
1. **Left (Trend)**: 1H/4H chart with your trend indicators. **NO Quark here.**
2. **Right (Execution)**: 1m chart with **Quark Dashboard**.
   - Left signals buy → Check right Quark
   - **Green** → Execute immediately
   - **Red** → Wait 5-10 minutes until green

---

<a name="中文"></a>
## 🇨🇳 中文

### 给你的交易系统装上"路况雷达"

Quark 是一个**市场微观结构分析工具**，专为高频执行决策设计。它实时监控流动性状况，在你下单前预测滑点成本。

### 核心组件

#### A. 柱状图 (滑点成本)
- **含义**：如果你市价砸入设定金额（如10万U），会损失多少**bps**（万分之一）
- **读法**：
  - **柱子很矮**：成本低，流动性好，随便买
  - **柱子突然变高**：成本飙升，盘口空了，**危险区**

#### B. 白色曲线 (实时Gamma)
- **含义**：当前市场微观结构压力水平
- **读法**：
  - **平缓**：市场情绪稳定
  - **突然抬头**：做市商撤单，恐慌积聚，**比价格下跌更早的预警**

#### C. 灰色横线 (基准Gamma)
- **含义**：该币种的"正常状态"（BTC=1.84, ETH=2.28）
- **读法**：白线靠近灰线=正常。白线远高于灰线=异常

### 红绿灯战术

| 模式 | 视觉 | 状态 | 操作 |
|------|------|------|------|
| 🟢 **绿灯** | 背景无色或微绿，Gamma平稳 | **流动性充足** | 全速运行。可用市价单。仓位拉满。 |
| 🟡 **黄灯** | 柱子变橙色，Gamma偏离 | **流动性变薄** | 禁止市价单。只用限价单。仓位减半。 |
| 🔴 **红灯** | **背景变红**，柱子变红且高，Gamma飙升 | **流动性枯竭/崩盘** | **停手！** 撤掉所有挂单。 |

### 实战案例

**场景A：健康的上涨**
- 价格：大阳线拉升
- Quark：柱子稍高但背景仍**绿/黄**，Gamma平稳
- **解读**：真实资金推动，**可以追**

**场景B：空头陷阱/假跌**
- 价格：快速下跌
- Quark：**背景未变红**，Gamma平稳
- **解读**：价格下跌但流动性还在，散户卖出或主力洗盘，**最佳抄底机会**

**场景C：流动性黑洞（最危险！）**
- 价格：小跌或横盘
- Quark：**Gamma白线90度垂直拉升**，背景瞬间**变红**
- **解读**：**快跑！**买盘已全部撤光。接下来1-5分钟，任何大卖单都会导致5-10%闪崩
- *Quark最值钱的时刻：它预判了崩盘*

### 右上角表格

| 字段 | 含义 |
|------|------|
| **Quark Status** | 当前状态 (GREEN/YELLOW/RED) |
| **Base Gamma** | 理论基准（BTC 1.84） |
| **Real-time Gamma** | 当前市场疯狂程度。3倍Base=极度非理性 |
| **Est. Cost (100k)** | 最实用的数字：5 bps = 滑点50U。50 bps = 500U。**太贵，放弃交易** |

### 时间框架要求

**⚠️ 关键：只能在1分钟图表上使用**

- **1m（黄金标准）**：唯一校准的时间框架。流动性黑洞只持续2-5分钟，更高时间框架会被平均掉
- **5m（可接受的妥协）**：趋势方向仍有效，但预警阈值需降低
- **1H+（绝对禁止）**：数学失真。成交量是1分钟的60倍，导致滑点成本看起来极低。永远绿色=误导

### 实战工作流

使用**双窗口布局**：
1. **左侧（趋势）**：1H/4H图+你的趋势指标。**这里不要开Quark**
2. **右侧（执行）**：1m图+**Quark仪表盘**
   - 左侧发出买入信号 → 看右侧Quark
   - **绿灯** → 立即下单
   - **红灯** → 等待5-10分钟直到变绿

---

<a name="日本語"></a>
## 🇯🇵 日本語

### 取引システムの「交通レーダー」

Quarkは、高頻度実行決定のために特別に設計された**市場ミクロ構造分析ツール**です。リアルタイムの流動性状況を監視し、注文前にスリッページコストを予測します。

### 主要コンポーネント

#### A. バーチャート（スリッページコスト）
- **意味**：設定金額（例：10万ドル）を成行注文した場合、何**bps**（ベーシスポイント）失うか？
- **読み方**：
  - **短いバー**：コスト低、流動性良好、安全に取引可能
  - **急上昇**：コスト急騰、板が薄い、**危険区域**

#### B. 白線（リアルタイムガンマ）
- **意味**：現在の市場ミクロ構造ストレスレベル
- **読み方**：
  - **平坦**：市場心理安定
  - **急上昇**：メーカー撤退、パニック蓄積、**価格下落前の早期警告**

#### C. 灰線（ベースガンマ）
- **意味**：資産の「正常状態」（BTC=1.84、ETH=2.28）
- **読み方**：白線が灰線付近=正常。白線が大幅に上=異常

### 信号機システム

| モード | 視覚 | 状態 | アクション |
|--------|------|------|-----------|
| 🟢 **緑** | 背景なし/薄緑、ガンマ安定 | **流動性豊富** | 全速。成行注文OK。100%容量。 |
| 🟡 **黄** | オレンジバー、ガンマ逸脱 | **流動性薄** | 成行禁止。指値のみ。ポジション半減。 |
| 🔴 **赤** | **赤背景**、高い赤バー、ガンマ急騰 | **流動性危機/崩壊進行中** | **停止！** 取引せず、注文全取消。 |

### 実戦シナリオ

**シナリオA：健全な上昇**
- 価格：大陽線
- Quark：バーやや高いが背景は**緑/黄**、ガンマ安定
- **判定**：実際の資金投入。**追従可能**

**シナリオB：ベアトラップ/偽の下落**
- 価格：急速な下落
- Quark：**背景は赤でない**、ガンマ安定
- **判定**：価格下落だが流動性維持。個人売りまたは洗い売り。**最良の押し目買い機会**

**シナリオC：流動性ボイド（最も危険）**
- 価格：小さな下落またはもみ合い
- Quark：**ガンマラインが90°垂直上昇**、背景が**赤**に
- **判定**：**逃げろ！**買い注文が消えた。次の1-5分で、大きな売り注文が5-10%のフラッシュクラッシュを引き起こす
- *Quarkの最も価値ある瞬間：崩壊を予測する*

### ダッシュボードテーブル

| 項目 | 意味 |
|------|------|
| **Quark Status** | 現在の状態 (GREEN/YELLOW/RED) |
| **Base Gamma** | 理論ベースライン（BTC 1.84） |
| **Real-time Gamma** | 現在の市場ストレス。ベースの3倍=極度の非合理性 |
| **Est. Cost (100k)** | 最も実用的な数字：5 bps = 50ドルのスリッページ。50 bps = 500ドル。**高すぎる、中止** |

### 時間枠要件

**⚠️ 重要：1分足チャートのみ使用**

- **1m（ゴールドスタンダード）**：唯一校正された時間枠。流動性ボイドは2-5分しか続かない。高い時間枠では平均化される
- **5m（許容できる妥協）**：トレンド方向は有効だが、閾値調整が必要
- **1H+（絶対禁止）**：数学的歪み。出来高は1分の60倍で、スリッページが artificially 低く見える。常に緑=誤導

### ワークフロー

**デュアルウィンドウレイアウト**を使用：
1. **左（トレンド）**：1H/4Hチャート+トレンド指標。**ここではQuarkを使用しない**
2. **右（実行）**：1mチャート+**Quarkダッシュボード**
   - 左が買いシグナル → 右のQuarkを確認
   - **緑** → 即座に実行
   - **赤** → 緑になるまで5-10分待機

---

<a name="한국어"></a>
## 🇰🇷 한국어

### 거래 시스템의 "교통 레이더"

Quark는 고빈도 실행 결정을 위해 특별히 설계된 **시장 미시구조 분석 도구**입니다. 실시간 유동성 상황을 모니터링하고 주문 전 슬리피지 비용을 예측합니다.

### 핵심 구성 요소

#### A. 막대 차트 (슬리피지 비용)
- **의미**: 설정 금액(예: 10만 달러)을 시장가 주문하면 얼마나 많은 **bps**(베이시스 포인트)를 잃게 되나요?
- **판독법**:
  - **짧은 막대**: 비용 낮음, 유동성 양호, 안전하게 거래 가능
  - **급등**: 비용 급등, 호가창 얇음, **위험 구역**

#### B. 흰색 선 (실시간 감마)
- **의미**: 현재 시장 미시구조 스트레스 수준
- **판독법**:
  - **평평**: 시장 심리 안정
  - **급등**: 마켓 메이커 철수, 공포 축적, **가격 하락 전 조기 경고**

#### C. 회색 선 (기준 감마)
- **의미**: 자산의 "정상 상태" (BTC=1.84, ETH=2.28)
- **판독법**: 흰색 선이 회색 선 근처 = 정상. 흰색 선이 훨씬 위 = 이상

### 신호등 시스템

| 모드 | 시각 | 상태 | 행동 |
|------|------|------|------|
| 🟢 **초록** | 배경 없음/연한 초록, 감마 안정 | **유동성 풍부** | 전속. 시장가 주문 OK. 100% 용량. |
| 🟡 **노랑** | 주황색 막대, 감마 편차 | **유동성 얇음** | 시장가 금지. 지정가만. 포지션 50% 감소. |
| 🔴 **빨강** | **빨간 배경**, 높은 빨간 막대, 감마 급등 | **유동성 위기/붕괴 진행 중** | **정지!** 거래하지 말고 모든 대기 주문 취소. |

### 실전 시나리오

**시나리오 A: 건전한 상승**
- 가격: 큰 양봉
- Quark: 막대가 약간 높지만 배경은 여전히 **초록/노랑**. 감마 안정
- **판결**: 실제 자금 유입.**추종 가능**

**시나리오 B: 베어 트랩/가짜 하띜**
- 가격: 급격한 하띜
- Quark:**배경이 빨강이 아님**, 감마 안정
- **판결**: 가격 하띜이지만 유동성 유지. 개인 매도 또는 세탁 거래.**최고의 저점 매수 기회**

**시나리오 C: 유동성 공백 (가장 위험)**
- 가격: 작은 하띜 또는 횡보
- Quark:**감마 선이 90° 수직 상승**, 배경이 **빨강**으로 변함
- **판결**:**도망쳐!** 매수 주문이 사라졌습니다. 다음 1-5분 내에 큰 매도 주문이 5-10% 플래시 크래시를 일으킬 것입니다
- *Quark의 가장 가치 있는 순간: 붕괴를 예측합니다*

### 대시보드 테이블

| 필드 | 의미 |
|------|------|
| **Quark Status** | 현재 상태 (GREEN/YELLOW/RED) |
| **Base Gamma** | 이론적 기준선 (BTC 1.84) |
| **Real-time Gamma** | 현재 시장 스트레스. 기준의 3배 = 극도의 비이성 |
| **Est. Cost (100k)** | 가장 실용적인 숫자: 5 bps = 50달러 슬리피지. 50 bps = 500달러.**너무 비쌈, 중단** |

### 시간대 요구사항

**⚠️ 중요: 1분 차트에서만 사용**

- **1m (골드 스탠다드)**: 유일하게 보정된 시간대. 유동성 공백은 2-5분만 지속됩니다. 높은 시간대에서는 평균화됩니다
- **5m (수용 가능한 타협)**: 추세 방향은 여전히 유효하지만 임계값 조정이 필요합니다
- **1H+ (절대 금지)**: 수학적 왜곡. 거래량은 1분의 60배로, 슬리피지가 인위적으로 낮게 보입니다. 항상 초록 = 오도

### 워크플로우

**듀얼 윈도우 레이아웃** 사용:
1. **왼쪽 (추세)**: 1H/4H 차트 + 추세 지표.**여기서는 Quark를 사용하지 마세요**
2. **오른쪽 (실행)**: 1m 차트 +**Quark 대시보드**
   - 왼쪽이 매수 신호 → 오른쪽 Quark 확인
   - **초록** → 즉시 실행
   - **빨강** → 초록이 될 때까지 5-10분 대기

---

<a name="русский"></a>
## 🇷🇺 Русский

### "Трафик-радар" для Вашей Торговой Системы

Quark — это **инструмент анализа микроструктуры рынка**, специально разработанный для решений по высокочастотному исполнению. Он отслеживает условия ликвидности в реальном времени и прогнозирует издержки проскальзывания до размещения ордера.

### Основные Компоненты

#### A. Столбчатая Диаграмма (Стоимость Проскальзывания)
- **Значение**: Если вы выставите рыночный ордер на установленную сумму (например, $100k), сколько **bps** (базисных пунктов) вы потеряете?
- **Чтение**:
  - **Короткие столбцы**: Низкая стоимость, хорошая ликвидность, безопасно торговать
  - **Внезапный скачок**: Стоимость резко растет. Ордербук истощается.**Опасная зона.**

#### B. Белая Линия (Гамма в Реальном Времени)
- **Значение**: Текущий уровень стресса микроструктуры рынка
- **Чтение**:
  - **Плоская**: Настроение рынка стабильно
  - **Внезапный скачок**: Маркетмейкеры выходят, нарастает паника.**Раннее предупреждение до падения цены.**

#### C. Серая Линия (Базовая Гамма)
- **Значение**: "Нормальное состояние" актива (BTC=1.84, ETH=2.28)
- **Чтение**: Белая линия рядом с серой = норма. Белая линия намного выше = аномалия.

### Система Светофора

| Режим | Визуал | Состояние | Действие |
|-------|--------|-----------|----------|
| 🟢 **Зеленый** | Нет/слабый зеленый фон, гамма стабильна | **Ликвидность избыточна** | Полная скорость. Рыночные ордера OK. 100% мощность. |
| 🟡 **Желтый** | Оранжевые столбцы, гамма отклоняется | **Ликвидность истощается** | Никаких рыночных ордеров. Только лимитные. Снизить размер позиции на 50%. |
| 🔴 **Красный** | **Красный фон**, высокие красные столбцы, скачок гаммы | **Кризис ликвидности / Идет крах** | **СТОП!** Не торговать. Отменить все отложенные ордера. |

### Реальные Сценарии

**Сценарий A: Здоровый Памп**
- Цена: Большая зеленая свеча
- Quark: Столбцы немного выше, но фон все еще **зеленый/желтый**. Гамма стабильна.
- **Вердикт**: Реальные деньги толкают.**Безопасно следовать.**

**Сценарий B: Медвежья Ловушка / Фейковое Падение**
- Цена: Быстрое снижение
- Quark:**Фон НЕ красный**, гамма стабильна
- **Вердикт**: Цена упала, но ликвидность сохранилась. Розничные продажи или отмывание.**Лучшая возможность купить на просадке.**

**Сценарий C: Пустота Ликвидности (САМОЕ ОПАСНОЕ)**
- Цена: Небольшое снижение или боковик
- Quark:**Линия гаммы стреляет вверх на 90°**, фон становится **КРАСНЫМ**
- **Вердикт**:**БЕЖИТЕ!** Биды исчезли. В следующие 1-5 минут любой крупный ордер на продажу вызовет флэш-крэш на 5-10%.
- *Самый ценный момент Quark: Он предсказывает крах.*

### Таблица Дашборда

| Поле | Значение |
|------|----------|
| **Quark Status** | Текущее состояние (GREEN/YELLOW/RED) |
| **Base Gamma** | Теоретический базовый уровень (BTC 1.84) |
| **Real-time Gamma** | Текущий стресс рынка. 3x Base = крайняя иррациональность |
| **Est. Cost (100k)** | Самое практичное число: 5 bps = $50 проскальзывания. 50 bps = $500.**Слишком дорого, отмена.** |

### Требования к Таймфрейму

**⚠️ КРИТИЧНО: Использовать ТОЛЬКО на 1-минутных графиках**

- **1m (Золотой Стандарт)**: Единственный откалиброванный таймфрейм. Пустоты ликвидности длятся 2-5 минут. На более высоких таймфреймах они усредняются.
- **5m (Приемлемый компромисс)**: Направление тренда все еще валидно, но пороги нуждаются в корректировке.
- **1H+ (АБСОЛЮТНО ЗАПРЕЩЕНО)**: Математическое искажение. Объем в 60 раз больше, что делает проскальзывание искусственно низким. Всегда зеленый = вводит в заблуждение.

### Рабочий Процесс

Используйте **двухоконный макет**:
1. **Слева (Тренд)**: График 1H/4H с вашими трендовыми индикаторами.**Здесь НЕТ Quark.**
2. **Справа (Исполнение)**: График 1m с**Дашбордом Quark**.
   - Слева сигнал на покупку → Проверьте Quark справа
   - **Зеленый** → Немедленно исполнить
   - **Красный** → Подождать 5-10 минут до зеленого

---

<a name="deutsch"></a>
## 🇩🇪 Deutsch

### Das "Verkehrs-Radar" für Ihr Handelssystem

Quark ist ein **Tool zur Analyse der Marktmikrostruktur**, das speziell für Hochfrequenz-Execution-Entscheidungen entwickelt wurde. Es überwacht die Liquiditätsbedingungen in Echtzeit und prognostiziert Slippage-Kosten, bevor Sie einen Auftrag erteilen.

### Kernkomponenten

#### A. Balkendiagramm (Slippage-Kosten)
- **Bedeutung**: Wenn Sie einen Marktauftrag über Ihren festgelegten Betrag (z.B. $100k) erteilen, wie viele **bps** (Basispunkte) verlieren Sie?
- **Leseweise**:
  - **Kurze Balken**: Niedrige Kosten, gute Liquidität, sicher zu handeln
  - **Plötzlicher Anstieg**: Kosten steigen. Orderbuch wird dünner.**Gefahrenzone.**

#### B. Weiße Linie (Echtzeit-Gamma)
- **Bedeutung**: Aktueller Stresslevel der Marktmikrostruktur
- **Leseweise**:
  - **Flach**: Marktstimmung stabil
  - **Plötzlicher Anstieg**: Market Maker ziehen sich zurück, Panik baut sich auf.**Frühwarnung vor Preisrückgang.**

#### C. Graue Linie (Basis-Gamma)
- **Bedeutung**: "Normalzustand" des Assets (BTC=1.84, ETH=2.28)
- **Leseweise**: Weiße Linie nahe grau = normal. Weiße Linie weit darüber = Anomalie.

### Ampelsystem

| Modus | Visuell | Zustand | Aktion |
|-------|---------|---------|--------|
| 🟢 **Grün** | Kein/schwacher grüner Hintergrund, Gamma stabil | **Liquidität reichlich** | Volle Geschwindigkeit. Marktaufträge OK. 100% Kapazität. |
| 🟡 **Gelb** | Orange Balken, Gamma abweichend | **Liquidität wird dünner** | Keine Marktaufträge. Nur Limit-Orders. Positionsgröße um 50% reduzieren. |
| 🔴 **Rot** | **Roter Hintergrund**, hohe rote Balken, Gamma-Anstieg | **Liquiditätskrise / Crash im Gange** | **STOP!** Nicht handeln. Alle ausstehenden Aufträge stornieren. |

### Reale Szenarien

**Szenario A: Gesunder Pump**
- Preis: Große grüne Kerze
- Quark: Balken etwas höher, aber Hintergrund immer noch **grün/gelb**. Gamma stabil.
- **Urteil**: Echtes Geld drückt.**Sicher zu folgen.**

**Szenario B: Bärenfalle / Gefälschter Drop**
- Preis: Schneller Rückgang
- Quark:**Hintergrund NICHT rot**, Gamma stabil
- **Urteil**: Preis gefallen, aber Liquidität intakt. Einzelhandelsverkäufe oder Wash Trading.**Beste Dip-Kauf-Gelegenheit.**

**Szenario C: Liquiditätsleere (AM GEFÄHRLICHSTEN)**
- Preis: Kleiner Rückgang oder Seitwärts
- Quark:**Gamma-Linie schießt 90° nach oben**, Hintergrund wird **ROT**
- **Urteil**:**RENNEN!** Gebote sind verschwunden. In den nächsten 1-5 Minuten wird jede große Verkaufsorder einen 5-10% Flash-Crash verursachen.
- *Der wertvollste Moment von Quark: Es prognostiziert den Crash.*

### Dashboard-Tabelle

| Feld | Bedeutung |
|------|-----------|
| **Quark Status** | Aktueller Zustand (GREEN/YELLOW/RED) |
| **Base Gamma** | Theoretische Basislinie (BTC 1.84) |
| **Real-time Gamma** | Aktueller Marktstress. 3x Basis = extreme Irrationalität |
| **Est. Cost (100k)** | Praktischste Zahl: 5 bps = $50 Slippage. 50 bps = $500.**Zu teuer, Abbruch.** |

### Zeitrahmen-Anforderungen

**⚠️ KRITISCH: NUR auf 1-Minuten-Charts verwenden**

- **1m (Goldstandard)**: Einziger kalibrierter Zeitrahmen. Liquiditätsleeren dauern 2-5 Minuten. Höhere Zeitrahmen mitteln sie aus.
- **5m (Akzeptabler Kompromiss)**: Trendrichtung immer noch gültig, aber Schwellenwerte müssen angepasst werden.
- **1H+ (ABSOLUT VERBOTEN)**: Mathematische Verzerrung. Volumen ist 60x größer, was Slippage künstlich niedrig erscheinen lässt. Immer grün = irreführend.

### Arbeitsablauf

Verwenden Sie **Zweifenster-Layout**:
1. **Links (Trend)**: 1H/4H-Chart mit Ihren Trendindikatoren.**Hier KEIN Quark.**
2. **Rechts (Ausführung)**: 1m-Chart mit**Quark-Dashboard**.
   - Links Kaufsignal → Quark rechts prüfen
   - **Grün** → Sofort ausführen
   - **Rot** → 5-10 Minuten warten bis grün

---

<a name="türkçe"></a>
## 🇹🇷 Türkçe

### Ticaret Sisteminiz için "Trafik Radarı"

Quark, yüksek frekanslı yürütme kararları için özel olarak tasarlanmış bir **piyasa mikroyapı analiz aracıdır**. Gerçek zamanlı likidite koşullarını izler ve sipariş vermeden önce kayma maliyetlerini tahmin eder.

### Temel Bileşenler

#### A. Çubuk Grafiği (Kayma Maliyeti)
- **Anlamı**: Belirlenen tutarı (örneğin $100k) piyasa emriyle girerseniz, kaç **bps** (baz puan) kaybedersiniz?
- **Okuma**:
  - **Kısa çubuklar**: Düşük maliyet, iyi likidite, ticaret için güvenli
  - **Ani sıçrama**: Maliyet artıyor. Emir defteri inceliyor.**Tehlikeli bölge.**

#### B. Beyaz Çizgi (Gerçek Zamanlı Gama)
- **Anlamı**: Mevcut piyasa mikroyapısı stres seviyesi
- **Okuma**:
  - **Düz**: Piyasa duyarlılığı stabil
  - **Ani sıçrama**: Piyasa yapıcıları çekiliyor, panik oluşuyor.**Fiyat düşüşünden önce erken uyarı.**

#### C. Gri Çizgi (Temel Gama)
- **Anlamı**: Varlığın "normal durumu" (BTC=1.84, ETH=2.28)
- **Okuma**: Beyaz çizgi griye yakın = normal. Beyaz çizgi çok yukarıda = anomali.

### Trafik Işığı Sistemi

| Mod | Görsel | Durum | Eylem |
|-----|--------|-------|-------|
| 🟢 **Yeşil** | Yok/zayıf yeşil arka plan, Gama stabil | **Likidite bol** | Tam hız. Piyasa emirleri OK. %100 kapasite. |
| 🟡 **Sarı** | Turuncu çubuklar, Gama sapma | **Likidite inceliyor** | Piyasa emri yok. Sadece limit emirleri. Pozisyon boyutunu %50 azalt. |
| 🔴 **Kırmızı** | **Kırmızı arka plan**, yüksek kırmızı çubuklar, Gama sıçraması | **Likidite krizi / Çöküş devam ediyor** | **DUR!** Ticaret yapma. Tüm bekleyen emirleri iptal et. |

### Gerçek Dünya Senaryoları

**Senaryo A: Sağlıklı Pump**
- Fiyat: Büyük yeşil mum
- Quark: Çubuklar biraz daha yüksek ama arka plan hala **yeşil/sarı**. Gama stabil.
- **Karar**: Gerçek para itiyor.**Takip etmek güvenli.**

**Senaryo B: Ayı Tuzağı / Sahte Düşüş**
- Fiyat: Hızlı düşüş
- Quark:**Arka plan KIRMIZI değil**, Gama stabil
- **Karar**: Fiyat düştü ama likidite sağlam. Perakende satış veya yıkama ticareti.**En iyi dip alım fırsatı.**

**Senaryo C: Likidite Boşluğu (EN TEHLİKELİ)**
- Fiyat: Küçük düşüş veya yatay
- Quark:**Gama çizgisi 90° dikey olarak fırlıyor**, arka plan **KIRMIZI** oluyor
- **Karar**:**KAÇ!** Alış emirleri kayboldu. Sonraki 1-5 dakika içinde, herhangi büyük bir satış emri %5-10 flash çöküşüne neden olacak.
- *Quark'ın en değerli anı: Çöküşü tahmin eder.*

### Dashboard Tablosu

| Alan | Anlamı |
|------|--------|
| **Quark Status** | Mevcut durum (GREEN/YELLOW/RED) |
| **Base Gamma** | Teorik temel çizgi (BTC 1.84) |
| **Real-time Gamma** | Mevcut piyasa stresi. Temelin 3 katı = aşırı irrasyonellik |
| **Est. Cost (100k)** | En pratik sayı: 5 bps = $50 kayma. 50 bps = $500.**Çok pahalı, iptal.** |

### Zaman Dilimi Gereksinimleri

**⚠️ KRİTİK: SADECE 1 dakikalık grafiklerde kullanın**

- **1m (Altın Standart)**: Tek kalibre edilmiş zaman dilimi. Likidite boşlukları 2-5 dakika sürer. Daha yüksek zaman dilimlerinde ortalama alınır.
- **5m (Kabul Edilebilir Uzlaşma)**: Trend yönü hala geçerli, ancak eşiklerin ayarlanması gerekir.
- **1H+ (KESİNLİKLE YASAK)**: Matematiksel bozulma. Hacim 60 kat daha büyük, bu da kaymayı yapay olarak düşük gösterir. Her zaman yeşil = yanıltıcı.

### İş Akışı

**Çift pencere düzeni** kullanın:
1. **Sol (Trend)**: Trend göstergelerinizle 1H/4H grafiği.**Burada Quark YOK.**
2. **Sağ (Yürütme)**: **Quark Dashboard** ile 1m grafiği.
   - Sol alış sinyali → Sağdaki Quark'ı kontrol et
   - **Yeşil** → Hemen yürüt
   - **Kırmızı** → Yeşil olana kadar 5-10 dakika bekle

---

<div align="center">

**[⬅️ Back to Main README](../README.md)**

</div>
