package il.ac.tau.cs.sw1.hw3;

import java.util.Arrays;

public class ArrayUtils {
	
	public static int[] reverseArray(int[] array)
	{
		int temp; // temp value
		for(int i=0;i<array.length/2;i++){ // loop from the start of the array until the middle and swap
			temp = array[i];
			array[i] = array[array.length-i-1];
			array[array.length-i-1] = temp;
		}	
		return array;
		
	}
	
	public static int[] shiftArrayToTheRightCyclic(int[] array, int move)
	{
		if(move > 0){ // check if the value move is valid
			int temp; // temp value
			for(int i=0;i<move;i++){ // repeat the for loop "move" times
				for(int j=array.length-1;j>0;j--){ // move each cell once to the right
					//if((j+1) == array.length)
					temp = array[j-1];
					array[j-1] = array[j];
					array[j] = temp;
				}
			}
		}
		return array;
		
	}
	
	public static int alternateSum(int[] array)
	{
		int maxAlternateSum = 0; // init maxAlternateSum but the first calcSum value will be set as the temp max
		int temp; // temp value
		for(int j=array.length-1;j>=0;j--){ // j starts at the end of the array and moves backwards
			for(int i=0;i<=j;i++){ // i starts at the start of the array and moves forwards
				temp = calcSum(array, i, j);
				if((maxAlternateSum < temp) || (i == 0 && j == array.length-1)){ // check also the initial value
					maxAlternateSum = temp;
				}
			}
		}
		return maxAlternateSum;
		
	}
	
	/**
	 * 
	 * @param array
	 * @param i
	 * @param j
	 * @return the alternateSum as defined in q3 from index i to index j
	 */
	private static int calcSum(int[] array, int i, int j){
		int sum = array[i];
		int sign = 0;
		for(int k=i+1;k<=j;k++){
			if(sign == 0){
				sum -= array[k];
				sign = 1;
			}
			else{
				sum += array[k];
				sign = 0;
			}
		}
		return sum;
	}
	
	public static int findPath(int[][] m, int i, int j)
	{
		if(i == j){ // if we got to the same node, return 1
			return 1;
		}
		for(int k=0;k<m[0].length;k++){ // loop through all the nodes neighbors.
			if(m[i][k] == 1 && k != i){ // if neighbor exists and its not himself recursively search with the node neighbor 
				m[k][i] = 0; // remove the option to go back where we came from
				return findPath(m, k, j);
			}
		}
		return 0; // if no path exists return 0
		
	}

}
