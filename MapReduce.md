Map Reduce ::

{
	"_id" : ObjectId("592055e2b6472222686371fc"),
	"custID" : "A012",
	"amount" : 500,
	"status" : "A"
},
{
	"_id" : ObjectId("592056c4b647222268637204"),
	"custID" : "A013",
	"amount" : 300,
	"status" : "D"
},
{
	"_id" : ObjectId("592056c4b647222268637202"),
	"custID" : "A012",
	"amount" : 200,
	"status" : "A"
},
{
	"_id" : ObjectId("592056c4b647222268637203"),
	"custID" : "A014",
	"amount" : 60,
	"status" : "B"
}

var mf = function(){
    emit(this.custID,this.amount);
};

var rf = function(custID,values){
    var sum =0;
    for(var i =0;i<values.length;i++){
        sum = values[i]+sum;
    }
    return sum;
};
db.custom.mapReduce(mf,rf,{out:"result"});



Another example of Map Reduce ::  

 String  mapf = function(){       
                     var values = this.docText.toLowerCase();     
                     var count = 0;     
                     if(values != null && values!=      && values.length>1){     
                         
                     count = values.split(    searchQuery    .toLowerCase()).length - 1;     
                            
                     }    
                     if(count > 0){      
                     emit(this.docID,count);}      
                 };    
				 
        String reduceMap =    function(key,values){      
                         
                 return values;      
                    
                 };     
