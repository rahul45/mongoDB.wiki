## SetUp steps:
1.install MongoDB software   
2.create two directory inside any directory:  
  a.log  
  b.data  
3.create one config file and name it with extension .config   
  put the below path inside the file  
  dbpath=<location of your data directory>  
  logpath=<location of you log directory>  
  diaglog=<3 (anything want just check the validity)>  
4.save this file and goto the mongoDB installed directory and   
  go inside the /bin directory   
5.Run the below command for restarting the server:  
 mongod.exe --config="D:\mongoDB\config\configfileName.config"   
6.Now open another prompt and just write command >mongo and hit enter you will be inside the mongoDB  
 check again if you find any error:  



