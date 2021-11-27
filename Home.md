#include <iostream>

using namespace std;

void innerloop(int i){
   
    int line_length = 22;
 
    for (int j=0; j < line_length; j++){
     
        if ((j>=(i*2)) && (j<(line_length-(i*2))))
       
        {
            cout<<"!";
        } // if ((j>=(i*2)))
       
        else
       
        { // if ((j>=(i*2)))
           
            cout<<"\\";
        }
           
       
           
     } // for (int j=0; j < line_length; j++)

   
} // end of inner loop function


int main()
{
   
 
 for (int i1=0; i1 < 6; i1++){
     
    cout << "\n";
   
    innerloop(i1);
     
     
 } // for (int i=0; i < 6; i++)

 return 0;
} // main





