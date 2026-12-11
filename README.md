# Eventos.java
public class Eventos {

    static String formatarHora(int horas, int minutos) {
        return String.format("%02d:%02d", horas, minutos);
    }

    static int calcularEncerramento(int inicioHHMM, int duracaoMinutos) {
        int minutosInicio = (inicioHHMM / 100) * 60 + inicioHHMM % 100;
        int minutosDoDia = minutosInicio + duracaoMinutos;
        int horas = (minutosDoDia / 60) % 24;
        int minutos = minutosDoDia % 60;
        return horas * 100 + minutos;
    }

    static void exibirEvento(int inicio, int duracao) {
        int fim = calcularEncerramento(inicio, duracao);
        System.out.printf(" Hora de inicio: %s\n", formatarHora(inicio / 100, inicio % 100));
        System.out.printf(" Duração: %s\n", formatarHora(duracao / 60, duracao % 60));
        System.out.printf(" Hora de encerramento: %s\n", formatarHora(fim / 100, fim % 100));
    }

    static void listarNomesEventos(String[] nomes, int ultimoIndice) {
        for (int i = 1; i <= ultimoIndice + 1; i++) {
            System.out.printf(" %d - %s\n", i, nomes[i - 1]);
        }
    }

    public static void main(String[] args) {
        java.util.Scanner teclado = new java.util.Scanner(System.in);
        String[] nomeEvento = new String[100];