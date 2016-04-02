**Use Case:**    
**Use Case Name:**     
**Primary Actor:**    
**Goal:**         
**Trigger:**        
**Precondition:**            
**Postcondition:**         
  
**Basic Flow**      
 

**Exceptions**        


    public test extends ActivityInstrumentationTestCase7 {

        public void Test(){
            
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