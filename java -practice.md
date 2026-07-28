package dsaplacement;
import java.util.*;

public class hlo {
	public static void main(String[]args) {
    Scanner sc =new Scanner(System.in);
    int n=3;
    System.out.println("Enter your ticket number\n");
    for(int i =0;i<=n;i++) {
    
  
    int number= sc.nextInt();
    System.out.println("the ticket number is :"+number);
	}
    
    System.out.println("The tickets are printed\n");
   
    
}
}




2)
package dsaplacement;
import java.util.*;

public class hlo {
	public static void main(String[]args) {
    Scanner sc =new Scanner(System.in);
    int n=8;
   
    for(int i =0;i<n;i++) {
    
 
    System.out.println("Product" +i + "packed");
	
   
    
}
}
}
3)water capacity
package dsaplacement;
import java.util.*;

public class hlo {
	public static void main(String[]args) {
    Scanner sc =new Scanner(System.in);
    int i=10;
   
   while(i<=50) {
	   System.out.println("the water capacity is "+i);
	   i=i+10;
	   
   
    
}
   System.out.println("the tank is full");
}
}

 
 4) fibnoci series
package dsaplacement;
import java.util.*;

public class hlo {
	public static void main(String[]args) {
    Scanner sc =new Scanner(System.in);
           int a=0;
           int b=1;
           System.out.println(a);
           System.out.println(b);
           
           int c=sc .nextInt();
           int i =0;
           while(i<c) {
        	   int v=a+b;
        	   a=b;
        	   b=v;
        	   System.out.print(" "+v);
        	   i++;
        	  
        	   
      
        	   																									
        	   
           }
	}
}
	
	
5) counting the number of digits
package dsaplacement;
import java.util.*;

public class hlo {
	public static void main(String[]args) {
    Scanner sc =new Scanner(System.in);
           int a=sc.nextInt();
           int count=0;
           int i=0;
           int n=0;
           while(i<=n) {
        	   n=a%10;
           count++;
           a=a/10;
           i++;
	}
           System.out.print(count);
	}
}
          
	
	
	
 6) deleting array
package dsaplacement;
import java.util.*;

public class hlo {
	public static void main(String[]args) {
    Scanner sc =new Scanner(System.in);
           int arr[]= {10,20,30,40,50};
           int n=arr.length;
           System.out.println("the lenght of the array is "+ n);
           System.out.println("enter the position where you want to delete ");
           int pos=sc.nextInt();
           for(int i=pos;i<n-1;i++) {
        
        	   arr[i]=arr[i+1];
        	   
           }
           n--;
        	   
           
           for(int i=0;i<n;i++) {
        	   System.out.println(arr[i]+"");
           }
        
        	   
           }
}




7)linear search
package dsaplacement;
import java.util.*;

public class hlo {
	public static void main(String[]args) {
    Scanner sc =new Scanner(System.in);
         int n=sc.nextInt(); 
         System.out.print("enter number of elemnts in array");
		  
           int arr[]=new int[n];
           for(int i=0;i<n;i++) {
        
        	   arr[i]=sc.nextInt();
        	   
           }
           int key=sc.nextInt();
         
        
        	   for(int i=0;i<n;i++) {
        	   if(key ==arr[i]) {
        		   System.out.print("element found at index "+i);
        		   return;
        		  
        	   }
        	 
           }
           System.out.print(-1);
		   
           
        
        	   
           }
}
           
           
           
	
          
	
	
	
 
		
	
           
           
           
	
          
	
	
	
 
		
	           
           
	
          
	
	
	
 
		
	
		
		
 
		
	  
    
 
		
	
 
   
    
 
		
	

 
   
    
 
		
	
