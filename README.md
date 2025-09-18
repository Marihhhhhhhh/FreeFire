# FreeFire

#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define MAX_ITENS 10

// ------------------- Estrutura do Item -------------------
typedef struct {
    char nome[30];
    char tipo[20];
    int quantidade;
} Item;

// ------------------- Funções do Inventário -------------------

// Cadastra um novo item na mochila
void inserirItem(Item mochila[], int *numItens) {
    if (*numItens >= MAX_ITENS) {
        printf("⚠️  A mochila está cheia! Não é possível adicionar mais itens.\n");
        return;
    }

    Item novo;
    printf("Digite o nome do item: ");
    scanf(" %[^\n]", novo.nome); // lê string com espaços
    printf("Digite o tipo do item (arma, municao, cura, ferramenta...): ");
    scanf(" %[^\n]", novo.tipo);
    printf("Digite a quantidade: ");
    scanf("%d", &novo.quantidade);

    mochila[*numItens] = novo;
    (*numItens)++;

    printf("✅ Item cadastrado com sucesso!\n");
}

// Remove um item da mochila pelo nome
void removerItem(Item mochila[], int *numItens) {
    if (*numItens == 0) {
        printf("⚠️  A mochila está vazia! Nenhum item para remover.\n");
        return;
    }

    char nome[30];
    printf("Digite o nome do item a ser removido: ");
    scanf(" %[^\n]", nome);

    int encontrado = -1;
    for (int i = 0; i < *numItens; i++) {
        if (strcmp(mochila[i].nome, nome) == 0) {
            encontrado = i;
            break;
        }
    }

    if (encontrado != -1) {
        for (int i = encontrado; i < (*numItens - 1); i++) {
            mochila[i] = mochila[i + 1];
        }
        (*numItens)--;
        printf("🗑️  Item removido com sucesso!\n");
    } else {
        printf("❌ Item não encontrado na mochila.\n");
    }
}

// Lista todos os itens da mochila
void listarItens(Item mochila[], int numItens) {
    printf("\n--- Inventário da Mochila ---\n");
    if (numItens == 0) {
        printf("[Mochila vazia]\n");
        return;
    }
    for (int i = 0; i < numItens; i++) {
        printf("%d) Nome: %s | Tipo: %s | Quantidade: %d\n",
               i + 1, mochila[i].nome, mochila[i].tipo, mochila[i].quantidade);
    }
    printf("-----------------------------\n");
}

// Busca um item pelo nome
void buscarItem(Item mochila[], int numItens) {
    if (numItens == 0) {
        printf("⚠️  A mochila está vazia! Nenhum item para buscar.\n");
        return;
    }

    char nome[30];
    printf("Digite o nome do item que deseja buscar: ");
    scanf(" %[^\n]", nome);

    for (int i = 0; i < numItens; i++) {
        if (strcmp(mochila[i].nome, nome) == 0) {
            printf("🔍 Item encontrado!\n");
            printf("Nome: %s | Tipo: %s | Quantidade: %d\n",
                   mochila[i].nome, mochila[i].tipo, mochila[i].quantidade);
            return;
        }
    }
    printf("❌ Item não encontrado na mochila.\n");
}

// ------------------- Função Principal -------------------
int main() {
    Item mochila[MAX_ITENS];
    int numItens = 0;
    int opcao;

    do {
        printf("\n=== Sistema de Inventário ===\n");
        printf("1 - Cadastrar item\n");
        printf("2 - Remover item\n");
        printf("3 - Listar itens\n");
        printf("4 - Buscar item\n");
        printf("0 - Sair\n");
        printf("Escolha uma opção: ");
        scanf("%d", &opcao);

        switch (opcao) {
            case 1:
                inserirItem(mochila, &numItens);
                listarItens(mochila, numItens);
                break;
            case 2:
                removerItem(mochila, &numItens);
                listarItens(mochila, numItens);
                break;
            case 3:
                listarItens(mochila, numItens);
                break;
            case 4:
                buscarItem(mochila, numItens);
                break;
            case 0:
                printf("👋 Encerrando o sistema de inventário...\n");
                break;
            default:
                printf("⚠️  Opção inválida! Tente novamente.\n");
        }
    } while (opcao != 0);

    return 0;
}
