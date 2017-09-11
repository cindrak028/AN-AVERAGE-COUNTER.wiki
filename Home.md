//Welcome to the AN-AVERAGE-COUNTER wiki!
//This is my code
//Actually I don't know much about GitHub.com, so please, if I do something wrong, say something.
//I still don't know where to put my code on :)
package averagecounter;

import java.util.Scanner;

/**
 *
 * @author Cahyadi Indra
 */
public class AverageCounter {

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        System.out.println("Berapa banyak bilangan yang akan dihitung rata ratanya ?");
        int NumberCount = input.nextInt();
        double[] number = new double[NumberCount];
        double total = 0;
        for (int i = 0; i < number.length; i++){
            System.out.println("Masukan nomor ke-" + (i+1));
            number[i] = input.nextDouble();
            total += number[i];
        }
        double average = total / NumberCount;
        System.out.println("Rata rata dari " + NumberCount + " nomor yang anda masukan adalah " 
                + average);
    }
    
}