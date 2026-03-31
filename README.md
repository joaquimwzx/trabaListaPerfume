```java
import java.util.ArrayList;     // Importa lista dinâmica
import java.util.Collections;  // Importa ordenação
import java.util.Scanner;      // Importa entrada de dados

public class PerfumeSistema {

    public static void main(String[] args) {

        Scanner scanner = new Scanner(System.in); // Objeto para ler dados do teclado
        ArrayList<String> perfumes = new ArrayList<>(); // Lista para guardar perfumes
        int opcao; // Variável do menu

        // Loop do menu (repete até escolher 0)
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

            // Verifica se o usuário digitou um número
            if (scanner.hasNextInt()) {
                opcao = scanner.nextInt(); // Lê número
            } else {
                System.out.println("Digite apenas números!");
                scanner.nextLine(); // Limpa entrada inválida
                opcao = -1; // Força opção inválida
            }

            scanner.nextLine(); // Limpa o ENTER do teclado

            switch (opcao) {

                case 1:
                    // Cadastrar perfume
                    System.out.print("Digite o nome do perfume: ");
                    String novoPerfume = scanner.nextLine(); // Lê nome
                    perfumes.add(novoPerfume); // Adiciona na lista
                    System.out.println("Perfume cadastrado com sucesso!");
                    break;

                case 2:
                    // Alterar perfume
                    System.out.print("Digite o nome do perfume que deseja alterar: ");
                    String antigo = scanner.nextLine();

                    // Verifica se existe na lista
                    if (perfumes.contains(antigo)) {
                        System.out.print("Digite o novo nome: ");
                        String novo = scanner.nextLine();

                        int index = perfumes.indexOf(antigo); // Pega posição
                        perfumes.set(index, novo); // Substitui valor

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

                        // Confirmação antes de excluir
                        if (confirm.equalsIgnoreCase("S")) {
                            perfumes.remove(excluir); // Remove da lista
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
                        for (String p : perfumes) { // Percorre lista
                            System.out.println("- " + p);
                        }
                    }
                    break;

                case 5:
                    // Mostrar quantidade
                    System.out.println("Quantidade de perfumes: " + perfumes.size());
                    break;

                case 6:
                    // Limpar lista inteira
                    System.out.print("Tem certeza que deseja limpar tudo? (S/N): ");
                    String confirmLimpar = scanner.nextLine();

                    if (confirmLimpar.equalsIgnoreCase("S")) {
                        perfumes.clear(); // Apaga tudo
                        System.out.println("Lista limpa!");
                    } else {
                        System.out.println("Operação cancelada.");
                    }
                    break;

                case 7:
                    // Pesquisar perfume
                    System.out.print("Digite o nome do perfume: ");
                    String busca = scanner.nextLine();

                    if (perfumes.contains(busca)) {
                        System.out.println("Perfume encontrado!");
                    } else {
                        System.out.println("Perfume não existe na lista.");
                    }
                    break;

                case 8:
                    // Ordenar lista
                    if (perfumes.isEmpty()) {
                        System.out.println("Lista vazia.");
                    } else {
                        // Faz uma cópia da lista original
                        ArrayList<String> copiaOriginal = new ArrayList<>(perfumes);

                        Collections.sort(perfumes); // Ordena em ordem alfabética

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
                    // Encerrar programa
                    System.out.println("Encerrando o sistema...");
                    break;

                default:
                    // Caso digite opção inválida
                    System.out.println("Opção inválida!");
            }

        } while (opcao != 0); // Continua até escolher sair

        scanner.close(); // Fecha o scanner
    }
}
```
