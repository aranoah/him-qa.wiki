1. Add chatId to stores

 query to add 
 
 db.getCollection('gMultipleAddressLiveService').update({},{$set:{"chatId":"hereiamcare@chat.hereiamconnect.in"}},{multi:true})