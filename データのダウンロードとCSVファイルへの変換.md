## CSVファイルの作成手順
以下の４段階があります。

1. 金融庁の[EDINET](https://disclosure.edinet-fsa.go.jp/)からZIPファイルをダウンロードします。
2. ZIPファイルの中からXBRLファイルを抽出します。
3. XBRLファイルから **summary-0.csv**, **summary-1.csv**, **summary-2.csv** を作ります。
4. **summary-0.csv**, **summary-1.csv**, **summary-2.csv** と会社情報から **summary-join.csv** を作ります。

このうち **1** の処理は３日くらいかかり、ダウンロードしたファイルは50GB以上になります。  
**1** と **2** の処理は省略して、 **2** で作ったデータを使って **3** 以降の処理をすることもできます。  
  
**3** と **4** の処理はGoogle Colaboratory でもできます。  
処理内容は以下の Jupyter ノートブックをご覧ください。  
  
[3の処理のノートブック](https://github.com/teatime77/xbrl-reader/blob/master/notebook/make_summary_012.ipynb)  
[4の処理ノートブック](https://github.com/teatime77/xbrl-reader/blob/master/notebook/make_summary_join.ipynb)  
  
**1** と **2** の処理手順は以下をご覧ください。  

### 動作環境設定

#### 動作環境
**Windows10** で **python 3.7** を使いました。

#### 1. XHTMLのパーサーをインストールします。

XHTMLをパースするのに **lxml** を使っています。  
[lxml - XML and HTML with Python](https://lxml.de/)  
  
pipでインストールできます。

```bash
pip install lxml
```

※ pythonで使う外部ライブラリは **lxml** だけです。

#### 2 gitでソースを取得します。

適当なフォルダーにソースをダウンロードします。

```bash
git clone https://github.com/teatime77/xbrl-reader.git
```

以下では **XBRL-HOME** というフォルダーにダウンロードしたとして説明します。

### 1.3: タクソノミファイルを取得します。

以下のURLからEDINETのタクソノミが入ったファイルをダウンロードして解凍します。  
[http://lkzf.info/xbrl/data/data-2019-11-01.zip](http://lkzf.info/xbrl/data/data-2019-11-01.zip)  
  
解凍した **data** フォルダーを **XBRL-HOME** の直下に入れます。  
以下のようなフォルダー構成になります。

```bash
XBRL-HOME - python
          - docs
          - web
          - data - EDINET - taxonomy
                          - EdinetcodeDlInfo.csv
```

### **2.** EDINETからZIPファイルをダウンロードします。

**python** フォルダーに移動して **download.py** を実行します。

```bash
cd XBRL-HOME/python
python download.py
```

ダウンロードしたZIPファイルは **XBRL-HOME/zip/download** に日付別のフォルダーに入ります。  
アプリは全上場企業の有価証券報告書、四半期報告書、半期報告書をダウンロードします。  
  
EDINETからは過去５年分のデータをダウンロードできますが、全部ダウンロードするのに、３日くらいかかります。  
全データ容量は５０GBくらいになります。

### 3. ZIPファイルの中からXBRLファイルを抽出します。

データが５０GBもあると取り扱いが不便なので、ZIPファイルからXBRLファイルだけを抽出します。

**python** フォルダーで以下を実行します。

```bash
python extract.py
```

会社ごとにXBRLファイルをまとめたZIPファイルが **XBRL-HOME/zip/extract** に入ります。
