import java.util.Scanner;

public class CuadradosMedios {

    static Scanner sc = new Scanner(System.in);
    static double[] r;
    static int[] fo;
    static int d, n, m;

    // Generar numeros mediante cuadrados medios
    static void generar(long x, int i) {
        if (i == n) return;

        long y = x * x;

        String num = String.format("%0" + (2 * d) + "d", y);
        int inicio = (num.length() - d) / 2;

        String centro = num.substring(inicio, inicio + d);
        long nuevo = Long.parseLong(centro);

        r[i] = nuevo / Math.pow(10, d);

        System.out.println("X = " + nuevo + "  R = " + r[i]);

        generar(nuevo, i + 1);
    }

    // Contar frecuencias observadas
    static void contar(int i) {
        if (i == n) return;

        int intervalo = (int)(r[i] * m);
        if (intervalo >= m) intervalo = m - 1;

        fo[intervalo]++;

        contar(i + 1);
    }

    // Calcular Chi-cuadrada
    static double chi(int i) {
        if (i == m) return 0;

        double fe = (double)n / m;
        double valor = (fo[i] - fe) * (fo[i] - fe) / fe;

        return valor + chi(i + 1);
    }

    public static void main(String[] args) {

        System.out.print("Digitos de la semilla: ");
        d = sc.nextInt();

        System.out.print("Semilla X: ");
        long x = sc.nextLong();

        System.out.print("Cantidad de numeros: ");
        n = sc.nextInt();

        r = new double[n];

        System.out.println("\nNumeros generados:");
        generar(x, 0);

        // Numero de intervalos
        m = (int)Math.sqrt(n);
        if (m < 2) m = 2;

        fo = new int[m];

        contar(0);

        System.out.println("\nChi-cuadrada");
        double resultado = chi(0);

        for (int i = 0; i < m; i++) {
            System.out.println("Intervalo " + (i + 1)
                    + " | FO = " + fo[i]
                    + " | FE = " + (double)n / m);
        }

        System.out.println("Chi calculada = " + resultado);

        // Valores criticos de tabla (95%)
        double tabla = 0;

        if (m == 2) tabla = 3.841;
        if (m == 3) tabla = 5.991;
        if (m == 4) tabla = 7.815;
        if (m == 5) tabla = 9.488;
        if (m == 6) tabla = 11.070;
        if (m == 7) tabla = 12.592;
        if (m == 8) tabla = 14.067;
        if (m == 9) tabla = 16.919;
        if (m == 10) tabla = 18.307;

        System.out.println("Chi de tabla = " + tabla);

        if (resultado < tabla) {
            System.out.println("SE ACEPTA LA UNIFORMIDAD");
        } else {
            System.out.println("SE RECHAZA LA UNIFORMIDAD");
        }
    }
}
