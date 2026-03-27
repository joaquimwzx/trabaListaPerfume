# trabaListaPerfume
``
import java.util.ArrayList;
import java.util.Collections;
import java.util.Scanner;

public class TesteNumero {

    public static void main(String[] args) {

        Scanner scanner = new Scanner(System.in);
        ArrayList<String> perfumes = new ArrayList<>();
        int opcao;

        do {
            System.out.println("\n===== MENU =====");
            System.out.println("1 - Cadastrar Perfume");
            System.out.println("2 - Alterar Perfume");
            System.out.println("3 - Excluir Perfume");
            System.out.println("4 - Listar Perfumes");
            System.out.println("5 - Quantidade de Perfumes");
            System.out.println("6 - Limpar Lista");
            System.out.println("7 - Pesquisar Perfume");
            System.out.println("8 - Ordenar Lista");
            System.out.println("0 - Sair");
            System.out.print("Escolha uma opção: ");
            opcao = scanner.nextInt();
            scanner.nextLine(); // limpar buffer

            switch (opcao) {

                case 1:
                    // Cadastrar perfume
                    System.out.print("Digite o nome do perfume: ");
                    String novoPerfume = scanner.nextLine();
                    perfumes.add(novoPerfume);
                    System.out.println("Perfume cadastrado com sucesso!");
                    break;

                case 2:
                    // Alterar perfume
                    System.out.print("Digite o nome do perfume que deseja alterar: ");
                    String antigo = scanner.nextLine();

                    if (perfumes.contains(antigo)) {
                        System.out.print("Digite o novo nome: ");
                        String novo = scanner.nextLine();
                        int index = perfumes.indexOf(antigo);
                        perfumes.set(index, novo);
                        System.out.println("Perfume alterado com sucesso!");
                    } else {
                        System.out.println("Perfume não encontrado.");
                    }
                    break;

                case 3:
                    // Excluir perfume
                    System.out.print("Digite o nome do perfume que deseja excluir: ");
                    String excluir = scanner.nextLine();

                    if (perfumes.contains(excluir)) {
                        System.out.print("Tem certeza? (S/N): ");
                        String confirm = scanner.nextLine();

                        if (confirm.equalsIgnoreCase("S")) {
                            perfumes.remove(excluir);
                            System.out.println("Perfume removido!");
                        } else {
                            System.out.println("Operação cancelada.");
                        }
                    } else {
                        System.out.println("Perfume não encontrado.");
                    }
                    break;

                case 4:
                    // Listar perfumes
                    if (perfumes.isEmpty()) {
                        System.out.println("Lista vazia.");
                    } else {
                        System.out.println("Lista de perfumes:");
                        for (String p : perfumes) {
                            System.out.println("- " + p);
                        }
                    }
                    break;

                case 5:
                    // Quantidade
                    System.out.println("Quantidade de perfumes: " + perfumes.size());
                    break;

                case 6:
                    // Limpar lista
                    System.out.print("Tem certeza que deseja limpar tudo? (S/N): ");
                    String confirmLimpar = scanner.nextLine();

                    if (confirmLimpar.equalsIgnoreCase("S")) {
                        perfumes.clear();
                        System.out.println("Lista limpa!");
                    } else {
                        System.out.println("Operação cancelada.");
                    }
                    break;

                case 7:
                    // Pesquisar
                    System.out.print("Digite o nome do perfume: ");
                    String busca = scanner.nextLine();

                    if (perfumes.contains(busca)) {
                        System.out.println("Perfume encontrado!");
                    } else {
                        System.out.println("Perfume não existe na lista.");
                    }
                    break;

                case 8:
                    // Ordenar
                    if (perfumes.isEmpty()) {
                        System.out.println("Lista vazia.");
                    } else {
                        // cópia da lista original
                        ArrayList<String> copiaOriginal = new ArrayList<>(perfumes);

                        // ordenar
                        Collections.sort(perfumes);

                        System.out.println("Lista ordenada:");
                        for (String p : perfumes) {
                            System.out.println("- " + p);
                        }

                        System.out.println("\nLista original:");
                        for (String p : copiaOriginal) {
                            System.out.println("- " + p);
                        }
                    }
                    break;

                case 0:
                    System.out.println("Encerrando o sistema...");
                    break;

                default:
                    System.out.println("Opção inválida!");
            }

        } while (opcao != 0);

        scanner.close();
    }
}
