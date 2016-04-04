**Use Case:** as a borrower, I want to be able to rate the owner of the item I am borrowing based on a 5-star scale  
**Use Case Name:** rateOwner      
**Primary Actor:** borrower     
**Goal:** to rate an owner           
**Trigger:** borrower submits rating             
**Precondition:** borrower's bid is accepted            
**Postcondition:** owner is rated by borrower upon receiving           
  
**Basic Flow**        
1. Borrower taps on star rating bar  
2. borrower taps on 'submit' button   
3. Application requests attribute from server                   
4. On success, application stores rating for owner           
5. Application redirects borrower back to 'Item Market Place'         

**Exceptions**         
3.0: A connection to the server cannot be established       
-3.1: Application notifies the owner that a connection could not be established        
-3.2: Application continues to step 5    

    public testRatingOwner extends ActivityInstrumentationTestCase7 {

        public void TestRatingOwner(){
            
        }

        public void testLiveConnection(){
            NetworkConnection connection=new NetworkConnection();
            try{
                connection.connect();
                assertTrue(connection.connect());
            }catch(NetworkNotAvailableException e){
                showMessage("Network is not available.\n");
                assertFalse(connect.connect());
            } 
        }
    }