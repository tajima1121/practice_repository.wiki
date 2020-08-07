T=imread('/Users/sail/Public/CV-CS_Data/CAMELYON_Data/tif/tumor/tumor_001.tif');  
  
   
function cropAndSaveBlock(bs)  
 save_loc ='/Users/sail/Public/CV-CS_Data/CAMELYON_Data/png/cut_4Ksize/tumor_001';  
 fileName = [save_loc, '/img', int2str(bs.location(1)), '_', int2str(bs.location(2)), '.png'];  
 imwrite(bs.data, fileName)   
end  
  
  
  
blockSize=[2160 3840];  
  
blockproc(T,blockSize,@cropAndSaveBlock);  
  
  
  
https://2.gigafile.nu/0814-k938604f7a12416fb131350b7a56638a5