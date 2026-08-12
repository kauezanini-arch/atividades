#include <stdio.h>
#include <string.h>

#define max 10

typedef struct {
    char pagina[max][50];
    int top;
} pilha;

void inicializar(pilha *p) {
    p->top = -1;
}

int esta_cheia(pilha *p) {
    return p->top == max - 1;
}

int esta_vazia(pilha *p) {
    return p->top == -1;
}

void visitar_pagina(pilha *p, char *nova_pagina) {
    if (esta_cheia(p)) {
        printf("\n[Erro] Histórico cheio! Não é possível navegar para mais páginas.\n");
        return;
    }
    p->top++;
    strcpy(p->pagina[p->top], nova_pagina);
    printf("\nNavegando para: %s\n", nova_pagina);
}

void voltar_pagina(pilha *p) {
    if (esta_vazia(p) || p->top == 0) {
        printf("\n[Aviso] Não há páginas anteriores para voltar!\n");
        return;
    }
    printf("\n[Botão Voltar] Saindo de: %s\n", p->pagina[p->top]);
    p->top--;
    printf("Você retornou para: %s\n", p->pagina[p->top]);
}

void mostrar_atual(pilha *p) {
    if (esta_vazia(p)) {
        printf("\nNenhuma página aberta no momento.\n");
    } else {
        printf("\nPágina atual: %s\n", p->pagina[p->top]);
    }
}

int main() {
    pilha historico;
    inicializar(&historico);
    
    int opcao;
    char url[50];

    visitar_pagina(&historico, "google.com");
    visitar_pagina(&historico, "github.com");
    visitar_pagina(&historico, "stackoverflow.com");

    do {
        mostrar_atual(&historico);
        printf("\n--- MENU NAVEGADOR ---\n");
        printf("1. Visitar nova página\n");
        printf("2. Clicar no botão 'Voltar'\n");
        printf("3. Sair do programa\n");
        printf("Escolha uma opção: ");
        scanf("%d", &opcao);
        getchar(); 

        switch(opcao) {
            case 1:
                printf("Digite a URL da página: ");
                fgets(url, 50, stdin);
                url[strcspn(url, "\n")] = 0;
                visitar_pagina(&historico, url);
                break;
            case 2:
                voltar_pagina(&historico);
                break;
            case 3:
                printf("\nFechando o navegador...\n");
                break;
            default:
                printf("\nOpção inválida!\n");
        }
    } while(opcao != 3);

    return 0;
}
