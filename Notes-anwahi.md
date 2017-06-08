**By javascript find all the **
var arr = ["804-EHR-MOSAIQ-42","920-EHR-MOSAIQ-42"]; 

for(var i=0;i<arr.length; i++){
   // print(arr[i]);
 printjson(db.clq000Patient.distinct("_id",{_id:{$regex:arr[i]}}));    

};

**Spring mongo declaration:**
/*db.patientAuditor.aggregate( [
            {$match:{status:"Completed"}},
    {$group:{
      _id:{userID:"$userID",patientId:"$patientID"},date:{$max:"$modifyDate"},
    }},

    {$group:{
      _id:{userID:"$_id.userID",week:{$week:"$date"},year:{$year:"$date"}},total:{$sum:1}
    }},
    {$sort:{
      userID:1,
              year:1,
              week:1
    }
    }
    ] )*/

    Aggregation aggregation = newAggregation(

            match(Criteria.where(ConfigService.STATUS).is(status)),
            group("userID", ConfigService.PATIENT_ID).max("modifyDate").as("date"),
            project().and("userID").as("userID")
                    .andExpression("week(date)").as("week")
                    .andExpression("year(date)").as("year")             ,
            group("userID", "week", "year").count().as("total"),
            project("total").and("userID").as("userID").and("year").as("year").and("week").as("week"),
            sort(Sort.Direction.ASC, "userID", "year", "week")
    );
    AggregationResults<Object> groupResults
            = mongoTemplateClq.aggregate(aggregation, configService.getPatientAuditCollectionName(), Object.class);
    List list= groupResults.getMappedResults();