T=imread('/Users/sail/Public/CV-CS_Data/CAMELYON_Data/tif/tumor/tumor_001.tif');  
  
blockSize=[2160 3840];  
  
blockproc(T,blockSize,@cropAndSaveBlock);  