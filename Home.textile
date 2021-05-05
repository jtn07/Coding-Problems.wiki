Code:
import java.util.*;
 class Solution {
public int largestRectangleArea(int[] A) {
        int len =A.length;
        if(len ==1)
        return A[0];
        int [] left= getleft(A);
        int [] right =getright(A);
        int Max=Integer.MIN_VALUE;
        for(int i=0;i<len;i++){
            int tempmax= 0;
             tempmax=((right[i]- left[i])+1) *A[i];
            Max=Math.max(Max,tempmax);
        }
        return Max;
    }
    public static int [] getleft(int []A){
        int len = A.length;
        int [] res=new int[len];
        Stack<Integer> s=new Stack<>();
        for(int i=0;i<len;i++){
            int value=A[i];
            if(s.empty())
            {
                res[i]=0;
                s.push(i);
                continue;
            }
            Stack<Integer> temp=new Stack<>();
            int k=0;
            while (! s.empty() && k==0){
                int t=s.pop();
                if(A[t] < value){
                    res[i]=t+1;
                    k++;
                }
                temp.push(t);
            }
            if(k==0)
            res[i]=0;
            
            while (!temp.empty()){
                int x=temp.pop();
                if(value>A[x])
                s.push(  x );
            }
            s.push(i);
        }
        
        return res;
    }
    public static int [] getright(int []A){
        int len = A.length;
        int [] res=new int[len];
        Stack<Integer> s=new Stack<>();
        for(int i=len-1;i>=0;i--){
            int value=A[i];
            if(s.empty())
            {
                res[i]=len-1;
                s.push(i);
                continue;
            }
            
            Stack<Integer> temp=new Stack<>();
            int k=0;
            while (!s.empty() && k==0){
                int t=s.pop();
                if(A[t] < value){
                    res[i]=t-1;
                    k++;
                    
                }
                temp.push(t);
                
            }
            if(k==0)
            res[i]=len-1;
            
            while (!temp.empty()){
                int x=temp.pop();
                if(value>A[x])
                s.push(x);
                
            }
            
            s.push(i);
            
        }
        int [] result =new int[len];
        for(int i=0;i<len;i++){
            result[i]=res[len-i-1];
        }
        
        return res ;
    }
}
public class Main{
public static void main(String args[]){
int [] arr={2, 1, 5, 6, 2, 3};
Solution s=new Solution(System.in);
System.out.println(s.solve(arr));
}
}

