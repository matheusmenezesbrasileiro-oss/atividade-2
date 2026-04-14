public class IMC {

    public static double calcularIMC(double peso, double altura) {
        return peso / (altura * altura);
    }

    public static String classificarIMC(double imc) {
        if (imc < 18.5) {
            return "Magreza";
        } else if (imc < 25) {
            return "Normal";
        } else if (imc < 30) {
            return "Sobrepeso";
        } else if (imc < 35) {
            return "Obesidade grau I";
        } else if (imc < 40) {
            return "Obesidade grau II";
        } else {
            return "Obesidade grau III";
        }
    }

    public static void main(String[] args) {
        double peso = 70;
        double altura = 1.75;

        double imc = calcularIMC(peso, altura);
        String classificacao = classificarIMC(imc);

        System.out.println("IMC: " + imc);
        System.out.println("Classificação: " + classificacao);
    }
}
