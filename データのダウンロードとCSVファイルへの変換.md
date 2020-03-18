## CSVファイルの作成手順
以下の４段階があります。

1. 金融庁の[EDINET](https://disclosure.edinet-fsa.go.jp/)からZIPファイルをダウンロードします。
2. ZIPファイルの中からXBRLファイルを抽出します。
3. XBRLファイルから **summary-0.csv**, **summary-1.csv**, **summary-2.csv** を作ります。
4. **summary-0.csv**, **summary-1.csv**, **summary-2.csv** と会社情報の表を連結します。

このうち **1** の処理は３日くらいかかり、ダウンロードしたファイルは50GB以上になります。  
**1** と **2** の処理は省略して、 **2** で作ったデータを使って **3** 以降の処理をすることもできます。  
  
**3** と **4** の処理はGoogle Colaboratory でもできます。  
処理内容は以下の Jupyter ノートブックをご覧ください。  
  
**3** の処理のノートブック [https://github.com/teatime77/xbrl-reader/blob/master/notebook/make_summary_012.ipynb](https://github.com/teatime77/xbrl-reader/blob/master/notebook/make_summary_012.ipynb)  
**4** の処理ノートブック [https://github.com/teatime77/xbrl-reader/blob/master/notebook/make_summary_join.ipynb](https://github.com/teatime77/xbrl-reader/blob/master/notebook/make_summary_join.ipynb)  
  
**1** と **2** の処理手順は以下をご覧ください。  