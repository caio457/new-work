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


Q1 AULA 05 

#include <stdio.h>
#include <locale.h>

int main (){

int prato , sobremesa , bebida , refeicao , calprato , calsobremesa , calbebida ; 

printf("digite seu prato : ");
scanf("%d" , &prato);
printf ("digite sua sobremesa : \n");
scanf("%d" , &sobremesa);
printf("digite sua bebida  : \n");
scanf("%d" , &bebida);

if(prato == 1)
{
calprato= 180;
	
}	
if (prato == 2 )
{
	calprato = 230  ;
}	
if (prato == 3 )
{
calprato = 250	;
}
if( prato == 4)
{
calprato = 350 ;	
}



if (sobremesa == 1)
{
calsobremesa= 75;
	
}	
 if (sobremesa  == 2 )
{
	calsobremesa = 110  ;
}
if (sobremesa  == 3 )
{
calsobremesa  = 170;	
}
if( sobremesa  == 4)
{
calsobremesa =200 	;	
}



if(bebida == 1)
{
calbebida = 20;
	
}	
 if (bebida == 2 )
{
	calbebida = 70  ;
}	
if (bebida == 3 )
{
calbebida = 100	;
}
if( prato == 4)
{
calbebida	= 65;	
}
	
	
printf("somas da calorias: %.d\n",  calprato + calsobremesa + calbebida);
	
	
return 0 ;	

}	

