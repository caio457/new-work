# new work

Q1
#include <stdio.h>
int main() {
    float raio;
    float area, comprimento;

    printf("Digite o raio do adesivo (em cm): ");
    scanf("%f", &raio);

    // Calculando a área
    area = 3.14159 * raio * raio; // pow (r,2)

    // Calculando o comprimento da borda
    comprimento = 2 * 3,14159 * raio;

    printf("Resultado\n");
    printf("Area do adesivo: %.2f cm^2\n", area);
    printf("Comprimento da borda: %.2f cm\n", comprimento);

    return 0;
}



Q2 :


#include <stdio.h>
#include <math.h>

int main() {
    float lado;
    float perimetro, area, diagonal;

    printf("Digite o valor do lado da placa (em cm): ");
    scanf("%f", &lado);

    perimetro = 4 * lado;
    area = lado * lado;
    diagonal = lado * sqrt(2);

    printf("resultado \n");
    printf("Perimetro total das bordas: %.2f cm\n", perimetro);
    printf("Area para verniz: %.2f cm^2\n", area);
    printf("Diagonal (canto a canto): %.2f cm\n", diagonal);

    return 0;
}


Q3 :


#include <stdio.h>

int main() {
    float A, B;
    float C, D;

    printf("Digite a leitura do sensor A: ");
    scanf("%f", &A);

    printf("Digite a leitura do sensor B: ");
    scanf("%f", &B);

    C = (A - B) * (A - B); // poe (a-b,2)
    D = (A * A) - (B * B);

    printf("\n Resultado\n");
    printf("Indicador C (A - B)^2: %.2f\n", C);
    printf("Indicador D (A^2 - B^2): %.2f\n", D);

    return 0;
}




