By javascript find all the 
var arr = ["804-EHR-MOSAIQ-42","920-EHR-MOSAIQ-42"]; 

for(var i=0;i<arr.length; i++){
   // print(arr[i]);
 printjson(db.clq000Patient.distinct("_id",{_id:{$regex:arr[i]}}));    

};