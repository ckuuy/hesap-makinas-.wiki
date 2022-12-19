import java.util.Scanner;
public class Main {
    public static void main(String[] args) {
        double sayi1, sayi2,sonuc;
        int secim;
        Scanner input = new Scanner(System.in);
        System.out.println("İlk sayıyı giriniz:");
        sayi1 = input.nextDouble();
        System.out.println("İkinci sayıyı giriniz:");
        sayi2 = input.nextDouble();

        System.out.println("1-TOPLAMA \n 2-ÇIKARMA \n 3-BÖLME \n 4-ÇARPMA");
        secim = input.nextInt();


        switch (secim) {
            case 1:
                sonuc=(sayi1+sayi2);
                System.out.println("Sonuç="+sonuc);
                break;
            case 2:
                sonuc=(sayi1-sayi2);
                System.out.println("Sonuç="+sonuc);
                break;
            case 3:
                sonuc = (sayi1/sayi2);
                System.out.println("Sonuç="+sonuc);
                break;
            case 4:
                sonuc= (sayi1*sayi2);
                System.out.println("Sonuç="+sonuc);
            default:
                System.out.println("YANLIŞ SEÇİM YAPTINIZ!");
        }



    }
    }
