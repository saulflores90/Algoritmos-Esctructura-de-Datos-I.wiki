Resolver usando Variables y operadores, mostrar el resultado x pantalla.
a-Calcula el volumen, de una habitación que tiene 5 m de largo, 4 m de ancho y 2.5 m de alto.

#include<iostream>
using namespace std;

int main()
{
double Lado, Alto, Ancho;
double volumen;
volumen = Lado * Alto * Ancho;
cout<<"Calculemos el volumen de un Rectangulo"<<endl;
cout<<"Ingrese Lado=";
cin>>Lado;
cout<<"Ingrese Alto=";
cin>>Alto;
cout<<"Ingrese Ancho=";
cin>>Ancho;
cout<<"Volumen="<< volumen;
return 0;
}

b-Escribe un programa en C++ que nos diga cuál es el volumen de un cono con un radio de la base de 14,5 y una altura de 26,79. La fórmula que debes usar es: (Pi x (radio)2 / altura) /3, recordar Pi=3.14.

#include<iostream>
using namespace std;

int main()
{
double Pi = 3.14 , Radio = 14.5, Superficie = 26.79;
double volumen;
volumen = (Pi * (Radio * Radio )/Superficie)/3;
cout<<"Calculemos el volumen de un Cono"<<endl;
cout<<"Volumen="<< volumen;
return 0;
}
 
