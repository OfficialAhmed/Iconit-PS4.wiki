# Uploading process

1. Navigate to Game folder via the FTP
2. Validate the image selected by user (most importantly the size >= 512)
3. Count the number of icons required (Both `DDS` & `PNG`)
4. Duplicate the user selected image
5. Backup the image before uploading
6. Upload and overwrite all to PS4

# Records
The following performance recorded by `Perf_counter Python 3.11`. 
The following process heavily depend on `CONNECTION SPEED` & `IMAGE SIZE`

## ICON0
|               |local FTP         | PS4 FTP    |  
|---------------|------------------|------------|
|1       	|0.2115            |1.1958      |
|2              |0.3873        	   |0.7005  	|
|AVG(seconds)   |0.2994	           |0.9482     	|

## PIC1
|               |local FTP         | PS4 FTP    |  
|---------------|------------------|------------|
|1       	|-                 |7.8837      |
|2              |-        	   |6.4363  	|
|AVG(seconds)   |-	           |7.1600     	|

