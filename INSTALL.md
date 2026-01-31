# 📖 Installation Guide | 安装指南 | インストールガイド

<div align="center">

**[English](#english-installation) | [中文](#中文安装指南) | [日本語](#日本語インストールガイド) | [한국어](#한국어-설치-가이드) | [Русский](#русский-гайд-по-установке) | [Deutsch](#deutsch-installationsanleitung) | [Türkçe](#türkçe-kurulum-kılavuzu)**

</div>

---

<a name="english-installation"></a>
## 🇺🇸 English Installation Guide

### Step-by-Step: Adding PineCode Indicators to TradingView

#### Step 1: Access Pine Editor

1. Go to [TradingView](https://www.tradingview.com) and log in to your account
2. Open any chart (e.g., BTC/USDT on Binance)
3. Click **"Pine Editor"** tab at the bottom of the screen

![Pine Editor Location](https://user-images.githubusercontent.com/placeholder/pine-editor-tab.png)

#### Step 2: Create New Indicator

1. Click **"New"** button in Pine Editor
2. Select **"Indicator"** from the dropdown menu
3. A template will appear - delete all the default code

#### Step 3: Copy & Paste Code

1. Open the desired `.pine` file from this repository:
   - For Resonance Alpha: [`resonance-alpha/omni.pine`](resonance-alpha/omni.pine)
   - For Vector Trinity: [`vector-trinity/indicator-I.pine`](vector-trinity/indicator-I.pine)
2. Copy the entire code (Ctrl+A, Ctrl+C)
3. Paste into Pine Editor (Ctrl+V)

#### Step 4: Save the Script

1. Click **"Save"** button (floppy disk icon)
2. Enter a name for your indicator:
   - Example: `RA_Omni` or `Trinity_Structure`
3. Click **"Save"** again

#### Step 5: Add to Chart

1. Click **"Add to Chart"** button (blue button with + icon)
2. The indicator will appear on your chart
3. You can find it in the indicator list on the chart

#### Step 6: Configure Settings (Optional)

1. Click the **gear icon** ⚙️ next to the indicator name on your chart
2. Adjust parameters as needed:
   - **Length/Rolling Period**: Default is 20 (suitable for most timeframes)
   - **StdDev Multipliers**: Default 1.0 (inner) / 2.0 (outer)
   - **Data Source**: Auto-detects based on symbol
3. Click **"OK"** to apply changes

### Troubleshooting

| Issue | Solution |
|-------|----------|
| "Study not authorized" | Free TradingView accounts have limited indicator slots. Upgrade or remove unused indicators |
| "Cannot compile script" | Check that you copied the entire code including `//@version=5` at the top |
| No signals appearing | Ensure you're on a supported market (crypto, stocks, forex) and timeframe (15m+) |
| Data source shows "HV" | Your symbol doesn't have VIX/DVOL data. The indicator automatically falls back to Historical Volatility |

### Recommended Settings by Market

| Market | Best Timeframes | Recommended Indicators |
|--------|-----------------|----------------------|
| Crypto (BTC/ETH) | 15m, 1H, 4H | RA_Omni, Trinity I+II+III |
| US Stocks (SPY/QQQ) | 1H, 4H, 1D | RA_Omni, Trinity I+II |
| Forex | 1H, 4H | Trinity I+II+III |
| Gold (XAUUSD) | 1H, 4H | RA_Omni |

---

<a name="中文安装指南"></a>
## 🇨🇳 中文安装指南

### 分步教程：将 PineCode 指标添加到 TradingView

#### 第一步：打开 Pine 编辑器

1. 访问 [TradingView](https://www.tradingview.com) 并登录账户
2. 打开任意图表（例如币安的 BTC/USDT）
3. 点击屏幕底部的 **"Pine编辑器"** 标签

#### 第二步：创建新指标

1. 点击 Pine 编辑器中的 **"新建"** 按钮
2. 从下拉菜单中选择 **"指标"**
3. 会出现模板代码 - 删除所有默认代码

#### 第三步：复制粘贴代码

1. 从本仓库打开所需的 `.pine` 文件：
   - Resonance Alpha：[`resonance-alpha/omni.pine`](resonance-alpha/omni.pine)
   - Vector Trinity：[`vector-trinity/indicator-I.pine`](vector-trinity/indicator-I.pine)
2. 复制全部代码（Ctrl+A, Ctrl+C）
3. 粘贴到 Pine 编辑器（Ctrl+V）

#### 第四步：保存脚本

1. 点击 **"保存"** 按钮（软盘图标）
2. 输入指标名称：
   - 例如：`RA_Omni` 或 `Trinity_Structure`
3. 再次点击 **"保存"**

#### 第五步：添加到图表

1. 点击 **"添加到图表"** 按钮（带 + 图标的蓝色按钮）
2. 指标将显示在图表上
3. 可以在图表的指标列表中找到它

#### 第六步：配置设置（可选）

1. 点击图表上指标名称旁边的 **齿轮图标** ⚙️
2. 根据需要调整参数：
   - **长度/滚动周期**：默认 20（适用于大多数时间框架）
   - **标准差倍数**：默认 1.0（内轨）/ 2.0（外轨）
   - **数据源**：根据交易对自动检测
3. 点击 **"确认"** 应用更改

### 常见问题解决

| 问题 | 解决方案 |
|------|---------|
| "Study not authorized" | 免费账户有指标数量限制，升级账户或删除不用的指标 |
| "Cannot compile script" | 确保复制了完整代码，包括顶部的 `//@version=5` |
| 没有信号出现 | 确保你在支持的市场（加密货币、股票、外汇）和时间框架（15分钟以上）|
| 数据源显示 "HV" | 你的交易对没有 VIX/DVOL 数据，指标自动回退到历史波动率 |

### 各市场推荐设置

| 市场 | 最佳时间框架 | 推荐指标 |
|------|-------------|---------|
| 加密货币 (BTC/ETH) | 15m, 1H, 4H | RA_Omni, Trinity I+II+III |
| 美股 (SPY/QQQ) | 1H, 4H, 1D | RA_Omni, Trinity I+II |
| 外汇 | 1H, 4H | Trinity I+II+III |
| 黄金 (XAUUSD) | 1H, 4H | RA_Omni |

---

<a name="日本語インストールガイド"></a>
## 🇯🇵 日本語インストールガイド

### ステップバイステップ：TradingViewへのPineCodeインジケーターの追加

#### ステップ1：Pineエディタにアクセス

1. [TradingView](https://www.tradingview.com)にアクセスし、アカウントにログイン
2. 任意のチャートを開く（例：BinanceのBTC/USDT）
3. 画面下部の**「Pineエディタ」**タブをクリック

#### ステップ2：新しいインジケーターを作成

1. Pineエディタで**「新規」**ボタンをクリック
2. ドロップダウンメニューから**「インジケーター」**を選択
3. テンプレートが表示される - デフォルトコードをすべて削除

#### ステップ3：コードをコピー＆ペースト

1. このリポジトリから目的の`.pine`ファイルを開く：
   - Resonance Alpha：[`resonance-alpha/omni.pine`](resonance-alpha/omni.pine)
   - Vector Trinity：[`vector-trinity/indicator-I.pine`](vector-trinity/indicator-I.pine)
2. コード全体をコピー（Ctrl+A, Ctrl+C）
3. Pineエディタに貼り付け（Ctrl+V）

#### ステップ4：スクリプトを保存

1. **「保存」**ボタン（フロッピーディスクアイコン）をクリック
2. インジケーターの名前を入力：
   - 例：`RA_Omni` または `Trinity_Structure`
3. 再度**「保存」**をクリック

#### ステップ5：チャートに追加

1. **「チャートに追加」**ボタン（+アイコンの青いボタン）をクリック
2. インジケーターがチャートに表示される
3. チャートのインジケーターリストで確認可能

#### ステップ6：設定を構成（オプション）

1. チャート上のインジケーター名の横にある**歯車アイコン**⚙️をクリック
2. 必要に応じてパラメータを調整：
   - **長さ/ローリング期間**：デフォルトは20（ほとんどの時間枠に適）
   - **標準偏差乗数**：デフォルト1.0（内側）/ 2.0（外側）
   - **データソース**：シンボルに基づいて自動検出
3. **「OK」**をクリックして変更を適用

### トラブルシューティング

| 問題 | 解決策 |
|------|--------|
| "Study not authorized" | 無料アカウントにはインジケータースロットの制限があります。アップグレードするか、未使用のインジケーターを削除 |
| "Cannot compile script" | 上部の`//@version=5`を含め、コード全体をコピーしたことを確認 |
| シグナルが表示されない | サポートされている市場（暗号通貨、株式、外国為替）と時間枠（15m+）を使用していることを確認 |
| データソースが"HV"と表示 | シンボルにVIX/DVOLデータがない。インジケーターは自動的にヒストリカルボラティリティにフォールバック |

### 市場別推奨設定

| 市場 | 推奨時間枠 | 推奨インジケーター |
|------|-----------|------------------|
| 暗号通貨 (BTC/ETH) | 15m, 1H, 4H | RA_Omni, Trinity I+II+III |
| 米国株 (SPY/QQQ) | 1H, 4H, 1D | RA_Omni, Trinity I+II |
| 外国為替 | 1H, 4H | Trinity I+II+III |
| ゴールド (XAUUSD) | 1H, 4H | RA_Omni |

---

---

<a name="한국어-설치-가이드"></a>
## 🇰🇷 한국어 설치 가이드

### 단계별: TradingView에 PineCode 지표 추가하기

#### 1단계: Pine 에디터 접속

1. [TradingView](https://www.tradingview.com)에 접속하여 계정에 로그인
2. 임의의 차트 열기 (예: Binance의 BTC/USDT)
3. 화면 하단의 **"Pine Editor"** 탭 클릭

#### 2단계: 새 지표 생성

1. Pine 에디터에서 **"New"** 버튼 클릭
2. 드롭다운 메뉴에서 **"Indicator"** 선택
3. 템플릿이 표시됨 - 기본 코드 모두 삭제

#### 3단계: 코드 복사 및 붙여넣기

1. 이 저장소에서 원하는 `.pine` 파일 열기:
   - Resonance Alpha: [`resonance-alpha/omni.pine`](resonance-alpha/omni.pine)
   - Vector Trinity: [`vector-trinity/indicator-I.pine`](vector-trinity/indicator-I.pine)
2. 전체 코드 복사 (Ctrl+A, Ctrl+C)
3. Pine 에디터에 붙여넣기 (Ctrl+V)

#### 4단계: 스크립트 저장

1. **"Save"** 버튼 (플로피 디스크 아이콘) 클릭
2. 지표 이름 입력:
   - 예: `RA_Omni` 또는 `Trinity_Structure`
3. 다시 **"Save"** 클릭

#### 5단계: 차트에 추가

1. **"Add to Chart"** 버튼 (+ 아이콘이 있는 파란색 버튼) 클릭
2. 지표가 차트에 표시됨
3. 차트의 지표 목록에서 확인 가능

#### 6단계: 설정 구성 (선택사항)

1. 차트의 지표 이름 옆 **기어 아이콘** ⚙️ 클릭
2. 필요에 따라 매개변수 조정:
   - **길이/롤링 기간**: 기본값 20 (대부분의 시간대에 적합)
   - **표준편차 승수**: 기본값 1.0 (낶쪽) / 2.0 (외쪽)
   - **데이터 소스**: 심볼 기반 자동 감지
3. **"OK"** 클릭하여 변경사항 적용

### 문제 해결

| 문제 | 해결책 |
|------|--------|
| "Study not authorized" | 물휴 TradingView 계정에는 지표 슬롯 제한이 있습니다. 업그레이드하거나 사용하지 않는 지표 제거 |
| "Cannot compile script" | 상단의 `//@version=5`를 포함하여 전체 코드를 복사했는지 확인 |
| 신호가 표시되지 않음 | 지원되는 시장(암호화폐, 주식, 외환) 및 시간대(15m+)를 사용하고 있는지 확인 |
| 데이터 소스가 "HV"로 표시 | 심볼에 VIX/DVOL 데이터가 없음. 지표가 자동으로 역사적 변동성으로 폴드백 |

### 시장별 권장 설정

| 시장 | 권장 시간대 | 권장 지표 |
|------|------------|----------|
| 암호화폐 (BTC/ETH) | 15m, 1H, 4H | RA_Omni, Trinity I+II+III |
| 미국 주식 (SPY/QQQ) | 1H, 4H, 1D | RA_Omni, Trinity I+II |
| 외환 | 1H, 4H | Trinity I+II+III |
| 금 (XAUUSD) | 1H, 4H | RA_Omni |

---

<a name="русский-гайд-по-установке"></a>
## 🇷🇺 Русский Гайд по Установке

### Пошаговая Инструкция: Добавление Индикаторов PineCode в TradingView

#### Шаг 1: Доступ к Pine Editor

1. Перейдите на [TradingView](https://www.tradingview.com) и войдите в аккаунт
2. Откройте любой график (например, BTC/USDT на Binance)
3. Нажмите вкладку **"Pine Editor"** внизу экрана

#### Шаг 2: Создание Нового Индикатора

1. Нажмите кнопку **"New"** в Pine Editor
2. Выберите **"Indicator"** из выпадающего меню
3. Появится шаблон - удалите весь стандартный код

#### Шаг 3: Копирование и Вставка Кода

1. Откройте нужный файл `.pine` из этого репозитория:
   - Для Resonance Alpha: [`resonance-alpha/omni.pine`](resonance-alpha/omni.pine)
   - Для Vector Trinity: [`vector-trinity/indicator-I.pine`](vector-trinity/indicator-I.pine)
2. Скопируйте весь код (Ctrl+A, Ctrl+C)
3. Вставьте в Pine Editor (Ctrl+V)

#### Шаг 4: Сохранение Скрипта

1. Нажмите кнопку **"Save"** (иконка дискеты)
2. Введите название индикатора:
   - Например: `RA_Omni` или `Trinity_Structure`
3. Нажмите **"Save"** еще раз

#### Шаг 5: Добавление на График

1. Нажмите кнопку **"Add to Chart"** (синяя кнопка с иконкой +)
2. Индикатор появится на графике
3. Вы можете найти его в списке индикаторов на графике

#### Шаг 6: Настройка Параметров (Опционально)

1. Нажмите **иконку шестеренки** ⚙️ рядом с названием индикатора
2. Настройте параметры при необходимости:
   - **Length/Rolling Period**: По умолчанию 20 (подходит для большинства таймфреймов)
   - **StdDev Multipliers**: По умолчанию 1.0 (внутренняя) / 2.0 (внешняя)
   - **Data Source**: Автоопределение на основе символа
3. Нажмите **"OK"** для применения изменений

### Решение Проблем

| Проблема | Решение |
|----------|---------|
| "Study not authorized" | Бесплатные аккаунты имеют ограничение на количество индикаторов. Обновите аккаунт или удалите неиспользуемые индикаторы |
| "Cannot compile script" | Убедитесь, что скопировали весь код включая `//@version=5` в начале |
| Не появляются сигналы | Убедитесь, что используете поддерживаемый рынок (крипто, акции, форекс) и таймфрейм (15m+) |
| Источник данных показывает "HV" | Ваш символ не имеет данных VIX/DVOL. Индикатор автоматически переключается на Историческую Волатильность |

### Рекомендуемые Настройки по Рынкам

| Рынок | Лучшие Таймфреймы | Рекомендуемые Индикаторы |
|-------|-------------------|-------------------------|
| Криптовалюта (BTC/ETH) | 15m, 1H, 4H | RA_Omni, Trinity I+II+III |
| Акции США (SPY/QQQ) | 1H, 4H, 1D | RA_Omni, Trinity I+II |
| Форекс | 1H, 4H | Trinity I+II+III |
| Золото (XAUUSD) | 1H, 4H | RA_Omni |

---

<a name="deutsch-installationsanleitung"></a>
## 🇩🇪 Deutsch Installationsanleitung

### Schritt-für-Schritt: PineCode-Indikatoren zu TradingView Hinzufügen

#### Schritt 1: Zugriff auf Pine Editor

1. Gehen Sie zu [TradingView](https://www.tradingview.com) und melden Sie sich an
2. Öffnen Sie ein beliebiges Chart (z.B. BTC/USDT auf Binance)
3. Klicken Sie auf die Registerkarte **"Pine Editor"** am unteren Bildschirmrand

#### Schritt 2: Neuen Indikator Erstellen

1. Klicken Sie im Pine Editor auf die Schaltfläche **"New"**
2. Wählen Sie **"Indicator"** aus dem Dropdown-Menü
3. Eine Vorlage erscheint - löschen Sie den gesamten Standardcode

#### Schritt 3: Code Kopieren & Einfügen

1. Öffnen Sie die gewünschte `.pine`-Datei aus diesem Repository:
   - Für Resonance Alpha: [`resonance-alpha/omni.pine`](resonance-alpha/omni.pine)
   - Für Vector Trinity: [`vector-trinity/indicator-I.pine`](vector-trinity/indicator-I.pine)
2. Kopieren Sie den gesamten Code (Ctrl+A, Ctrl+C)
3. Fügen Sie ihn in den Pine Editor ein (Ctrl+V)

#### Schritt 4: Skript Speichern

1. Klicken Sie auf die Schaltfläche **"Save"** (Diskettensymbol)
2. Geben Sie einen Namen für Ihren Indikator ein:
   - Beispiel: `RA_Omni` oder `Trinity_Structure`
3. Klicken Sie erneut auf **"Save"**

#### Schritt 5: Zum Chart Hinzufügen

1. Klicken Sie auf die Schaltfläche **"Add to Chart"** (blaue Schaltfläche mit +-Symbol)
2. Der Indikator erscheint auf Ihrem Chart
3. Sie finden ihn in der Indikatorliste auf dem Chart

#### Schritt 6: Einstellungen Konfigurieren (Optional)

1. Klicken Sie auf das **Zahnrad-Symbol** ⚙️ neben dem Indikatornamen
2. Passen Sie die Parameter nach Bedarf an:
   - **Length/Rolling Period**: Standard ist 20 (geeignet für die meisten Zeitrahmen)
   - **StdDev Multipliers**: Standard 1.0 (innen) / 2.0 (außen)
   - **Data Source**: Automatische Erkennung basierend auf Symbol
3. Klicken Sie auf **"OK"**, um Änderungen anzuwenden

### Fehlerbehebung

| Problem | Lösung |
|---------|--------|
| "Study not authorized" | Kostenlose TradingView-Konten haben begrenzte Indikator-Slots. Upgrade durchführen oder ungenutzte Indikatoren entfernen |
| "Cannot compile script" | Überprüfen Sie, ob Sie den gesamten Code einschließlich `//@version=5` am Anfang kopiert haben |
| Keine Signale erscheinen | Stellen Sie sicher, dass Sie einen unterstützten Markt (Krypto, Aktien, Forex) und Zeitrahmen (15m+) verwenden |
| Datenquelle zeigt "HV" | Ihr Symbol hat keine VIX/DVOL-Daten. Der Indikator fällt automatisch auf Historische Volatilität zurück |

### Empfohlene Einstellungen nach Markt

| Markt | Beste Zeitrahmen | Empfohlene Indikatoren |
|-------|-----------------|----------------------|
| Krypto (BTC/ETH) | 15m, 1H, 4H | RA_Omni, Trinity I+II+III |
| US-Aktien (SPY/QQQ) | 1H, 4H, 1D | RA_Omni, Trinity I+II |
| Forex | 1H, 4H | Trinity I+II+III |
| Gold (XAUUSD) | 1H, 4H | RA_Omni |

---

<a name="türkçe-kurulum-kılavuzu"></a>
## 🇹🇷 Türkçe Kurulum Kılavuzu

### Adım Adım: TradingView'e PineCode Göstergeleri Ekleme

#### Adım 1: Pine Editor'a Erişim

1. [TradingView](https://www.tradingview.com)'e gidin ve hesabınıza giriş yapın
2. Herhangi bir grafik açın (örneğin Binance'de BTC/USDT)
3. Ekranın altındaki **"Pine Editor"** sekmesine tıklayın

#### Adım 2: Yeni Gösterge Oluşturma

1. Pine Editor'da **"New"** düğmesine tıklayın
2. Açılır menüden **"Indicator"** seçin
3. Bir şablon belirecek - tüm varsayılan kodu silin

#### Adım 3: Kodu Kopyalama & Yapıştırma

1. Bu depodan istediğiniz `.pine` dosyasını açın:
   - Resonance Alpha için: [`resonance-alpha/omni.pine`](resonance-alpha/omni.pine)
   - Vector Trinity için: [`vector-trinity/indicator-I.pine`](vector-trinity/indicator-I.pine)
2. Tüm kodu kopyalayın (Ctrl+A, Ctrl+C)
3. Pine Editor'a yapıştırın (Ctrl+V)

#### Adım 4: Komut Dosyasını Kaydetme

1. **"Save"** düğmesine (disket simgesi) tıklayın
2. Göstergeniz için bir ad girin:
   - Örnek: `RA_Omni` veya `Trinity_Structure`
3. Tekrar **"Save"** düğmesine tıklayın

#### Adım 5: Grafiğe Ekleme

1. **"Add to Chart"** düğmesine (+ simgeli mavi düğme) tıklayın
2. Gösterge grafiğinizde görünecektir
3. Grafiğin gösterge listesinde bulabilirsiniz

#### Adım 6: Ayarları Yapılandırma (İsteğe Bağlı)

1. Grafikteki gösterge adının yanındaki **dişli simgesi** ⚙️'ne tıklayın
2. Gerektiğinde parametreleri ayarlayın:
   - **Length/Rolling Period**: Varsayılan 20 (çoğu zaman dilimi için uygundur)
   - **StdDev Multipliers**: Varsayılan 1.0 (iç) / 2.0 (dış)
   - **Data Source**: Sembole göre otomatik algılama
3. Değişiklikleri uygulamak için **"OK"** düğmesine tıklayın

### Sorun Giderme

| Sorun | Çözüm |
|-------|-------|
| "Study not authorized" | Ücretsiz TradingView hesaplarının sınırlı gösterge yuvası vardır. Yükseltme yapın veya kullanılmayan göstergeleri kaldırın |
| "Cannot compile script" | Üstteki `//@version=5` dahil tüm kodu kopyaladığınızı kontrol edin |
| Sinyaller görünmüyor | Desteklenen bir piyasa (kripto, hisse, forex) ve zaman dilimi (15m+) kullandığınızdan emin olun |
| Veri kaynağı "HV" gösteriyor | Sembolünüzde VIX/DVOL verisi yok. Gösterge otomatik olarak Tarihsel Volatilite'ye geri döner |

### Piyasa Bazında Önerilen Ayarlar

| Piyasa | En İyi Zaman Dilimleri | Önerilen Göstergeler |
|--------|----------------------|---------------------|
| Kripto (BTC/ETH) | 15m, 1H, 4H | RA_Omni, Trinity I+II+III |
| ABD Hisse (SPY/QQQ) | 1H, 4H, 1D | RA_Omni, Trinity I+II |
| Forex | 1H, 4H | Trinity I+II+III |
| Altın (XAUUSD) | 1H, 4H | RA_Omni |

---

## 🎥 Video Tutorials | 视频教程 | ビデオチュートリアル | 비디오 튜토리얼 | Видео Уроки | Video-Tutorials | Video Eğitimleri

- **Resonance Alpha Demo**: [YouTube](https://www.youtube.com/watch?v=yd8rioMla9Q)
- **Vector Trinity Demo**: [YouTube](https://www.youtube.com/watch?v=RBFILWgIbNI)

---

## 💡 Pro Tips | 专业提示 | プロのヒント | 프로 팁 | Профессиональные Советы | Profi-Tipps | Profesyonel İpuçları

1. **Combine Indicators**: Use RA_Omni with Trinity indicators for confirmation
2. **Timeframe Alignment**: Higher timeframes (4H, 1D) = more reliable signals
3. **Risk Management**: Never risk more than 2% per trade
4. **Backtesting**: Always test on historical data before live trading

---

<div align="center">

**[⬅️ Back to Main README](README.md)**

</div>
