# UKL-soal7
package latihanukl1;

import java.util.*;

public class soal7 {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);

        System.out.print("Masukkan jumlah jenis cookies: ");
        int n = input.nextInt();
        input.nextLine();

        String[] nama = new String[n];
        int[] produksi = new int[n];
        int[] jual = new int[n];
        int[] terjual = new int[n];
        int[] laba = new int[n];

        int totalLaba = 0;
        int indexMax = 0;

        for (int i = 0; i < n; i++) {
            System.out.println("\nCookies ke-" + (i + 1));

            System.out.print("Nama cookies: ");
            nama[i] = input.nextLine();

            System.out.print("Harga produksi per bungkus: ");
            produksi[i] = input.nextInt();

            System.out.print("Harga jual per bungkus: ");
            jual[i] = input.nextInt();

            System.out.print("Jumlah terjual: ");
            terjual[i] = input.nextInt();
            input.nextLine();

            int totalProduksi = produksi[i] * terjual[i];
            int totalPendapatan = jual[i] * terjual[i];

            laba[i] = totalPendapatan - totalProduksi;
            totalLaba += laba[i];

            if (laba[i] > laba[indexMax]) indexMax = i;
        }

        System.out.println("\n--------------------------------------------------------------");
        System.out.println("Nama Cookies | Total Biaya | Total Pendapatan | Laba/Rugi | Status");
        System.out.println("--------------------------------------------------------------");

        for (int i = 0; i < n; i++) {
            int totalProduksi = produksi[i] * terjual[i];
            int totalPendapatan = jual[i] * terjual[i];

            String status;
            if (laba[i] > 0) status = "Laba";
            else if (laba[i] < 0) status = "Rugi";
            else status = "Impas";

            System.out.println(
                nama[i] + " | Rp" + totalProduksi +
                " | Rp" + totalPendapatan +
                " | Rp" + laba[i] +
                " | " + status
            );
        }

        System.out.println("--------------------------------------------------------------");
        System.out.println("Total Laba/Rugi keseluruhan: Rp" + totalLaba);
        System.out.println("Cookies dengan laba tertinggi: " + nama[indexMax] + " (Rp" + laba[indexMax] + ")");
    }
}

