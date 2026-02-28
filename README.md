resposta 1: dotnet new webapi
resposta 3:// See https://aka.ms/new-console-template for more information
Console.WriteLine("Calculadora"); 
     Console.WriteLine("Digite o primeiro numero: ");
     double numero1 = Convert.ToDouble(Console.ReadLine());
      Console.WriteLine("Digite o segundo numero: ");
     double numero2 = Convert.ToDouble(Console.ReadLine());

     Console.WriteLine("Escolha a operação ");
     Console.WriteLine("1 Adição ");
     Console.WriteLine("2 subtração ");
     Console.WriteLine("3 multiplicação ");
     Console.WriteLine("4 Divisão ");
     
     int operação = Convert.ToInt32(Console.ReadLine());

    switch (operação)
{
    case 1:
    Console.WriteLine($"Resultado: {numero1 + numero2}");
    break;
        case 2:
    Console.WriteLine($"Resultado: {numero1 - numero2}");
    break;
        case 3:
    Console.WriteLine($"Resultado: {numero1 * numero2}");
    break;
        case 4:
        if (numero2 !=0)
    Console.WriteLine($"Resultado: {numero1 / numero2}");
        else
        Console.WriteLine("Erro: Divisão por zero não é permitida.");
    break;
    default:
    Console.WriteLine("Operação Invalida.");
    break;
} 
