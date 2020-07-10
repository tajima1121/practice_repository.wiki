# 0からASAP上でCAMELYONのtiff画像を表示するまでの流れ
###### 投稿日：2020/07/10 
### やること：
#### 　　Ⅰ．ASAPのインストール
#### 　　Ⅱ．CAMELYONからTIFF画像とアノテーションファイルを入手
#### 　　Ⅲ．ASAPを起動してTIFF画像とアノテーションファイルをセット

***
## Ⅰ．ASAPのインストール
**1．URLのサイトに飛んで、ASAP-1.9-win64.exe をダウンロードする。**  
　　ASAPダウンロードURL：https://github.com/computationalpathologygroup/ASAP/releases
<img src=https://user-images.githubusercontent.com/34154353/87160046-49ddab80-c2fd-11ea-8d3d-53ac027bfe7a.png width=640px>  
**2．ダウンロードしたASAP-1.9-win64.exe を実行する。**   
　　実行後、流れのままに操作するとASAPがインストールされる。  
<img src=https://user-images.githubusercontent.com/34154353/87161661-cec9c480-c2ff-11ea-829d-fac307cfb1a0.png width=80px>  

***
## Ⅱ．CAMELYONからTIFF画像とアノテーションファイルを入手
**URLのサイトに飛んで、リンパ節切片のTIFF画像、がん領域を示すアノテーションファイルをダウンロードする。**  
　　（今回は、TIFF画像：**tumor_001.tif**、アノテーションファイル：**lesion_annotations.zip 7.34MB**のURL）   
　　**GigaScience Database：**  
　　　　　　　TIFF画像ファイルURL：http://gigadb.org/dataset/view/id/100439/File_page/51  
　　　　アノテーションファイルURL：http://gigadb.org/dataset/100439  
<img src=https://user-images.githubusercontent.com/34154353/87165893-b9f02f80-c305-11ea-92c9-59c709825dc1.png width=640px>  
lesion_annotations.zipは展開する。

***
## Ⅲ．ASAPを起動してTIFF画像とアノテーションファイルをセット
**1．ASAPを起動する**  
**2．TIFF画像を設定する（今回は、tumor_001.tif）**  
　　左上のタブから、[File] > [Open] を左クリック、目的のTIFF画像ファイルを選ぶ。  
<img src=https://user-images.githubusercontent.com/34154353/87166785-038d4a00-c307-11ea-9529-c56b6badcb74.png width=640px>  
**3．アノテーションファイルを設定する(今回は、lesion_annotationsフォルダの中のtumor_001.xml)**   
　　左上の [Load] を左クリック、目的のアノテーションファイルを選ぶ。  
<img src=https://user-images.githubusercontent.com/34154353/87167147-7dbdce80-c307-11ea-94e8-fed69bf3c137.png width=640px>  
**青い線でがんの部分が示されていればOK↓↓**  
<img src=https://user-images.githubusercontent.com/34154353/87168229-23be0880-c309-11ea-89ed-d50e3bb35822.png width=640px>  

***
## おわり//