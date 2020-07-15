###### 作成日：2020/07/10　　　更新日：2020/07/15
### やること：
#### 　　Ⅰ．ASAPのインストール
#### 　　Ⅱ．CAMELYONのTIFFファイルとアノテーションファイルを入手
#### 　　Ⅲ．ASAPを起動してTIFFファイルとアノテーションファイルをセット

***

***
## Ⅰ．ASAPのインストール
**1．下のサイトに移動し、ASAP-1.9-win64.exe をダウンロードする。**  
　　ASAPのダウンロードURL：https://github.com/computationalpathologygroup/ASAP/releases  
　  
<img src=https://user-images.githubusercontent.com/34154353/87160046-49ddab80-c2fd-11ea-8d3d-53ac027bfe7a.png width=640px>  
　  
　  
**2．ダウンロードしたASAP-1.9-win64.exe を実行する。**   
　　実行後、流れのままに操作するとASAPがインストールされる。  
　  
<img src=https://user-images.githubusercontent.com/34154353/87161661-cec9c480-c2ff-11ea-829d-fac307cfb1a0.png width=80px>  

***

***
## Ⅱ．CAMELYONのTIFFファイルとアノテーションファイルを入手
**1．下のサイトに移動し、リンパ節切片のTIFFファイルをダウンロードする。**  
　　(今回は、TIFFファイル：**tumor_001.tif**、　アノテーションファイル：**lesion_annotations.zip 7.34MB**)  
　　TIFFファイルのダウンロードURL：http://gigadb.org/dataset/view/id/100439/File_page/51  
　  
<img src=https://user-images.githubusercontent.com/34154353/87499858-28cae100-c696-11ea-9280-f58960fdcd95.png width=640px>  
　  
　  
**2．下のサイトに移動し、がん領域を示すアノテーションファイルをダウンロードする。**  
　　アノテーションファイルのダウンロードURL：http://gigadb.org/dataset/100439/File_page/1  
　　ダウンロードした**lesion_annotations.zip**は展開する。  
　  
<img src=https://user-images.githubusercontent.com/34154353/87499665-ca056780-c695-11ea-9056-e5781aeacc09.png width=640px>  

***

***
## Ⅲ．ASAPを起動してTIFFファイルとアノテーションファイルをセット
**1．ASAPを起動する**  
**2．TIFFファイルを設定する**  
　　(今回は、**tumor_001.tif**)  
　　左上のタブから、[File] > [Open] を左クリック、目的のTIFFファイルを選ぶ。  
　  
<img src=https://user-images.githubusercontent.com/34154353/87500308-18673600-c697-11ea-915f-9e59c399a348.png width=640px>  
　  
　  
**3．アノテーションファイルを設定する**  
　　(今回は、**lesion_annotations**フォルダの中の**tumor_001.xml**)   
　　左上の [Load] を左クリック、目的のアノテーションファイルを選ぶ。  
　  
<img src=https://user-images.githubusercontent.com/34154353/87167147-7dbdce80-c307-11ea-94e8-fed69bf3c137.png width=640px>  
　  
　  
**青い線でがんの領域が示されていればOK↓↓**  
　  
<img src=https://user-images.githubusercontent.com/34154353/87168229-23be0880-c309-11ea-89ed-d50e3bb35822.png width=640px>  

***
## おわり//
CAMELYON16：https://camelyon16.grand-challenge.org/Data/