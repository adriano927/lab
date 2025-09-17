# lab
O Sistema para Estacionamento é uma aplicação de console desenvolvida em C# utilizando Programação Orientada a Objetos (POO). O objetivo do programa é gerenciar veículos em um estacionamento, permitindo operações básicas de cadastrar, remover e listar veículos, além de calcular o valor a ser pago pelo tempo de permanência.

using System;
using System.Collections.Generic;

namespace SistemaEstacionamento
{
    class Estacionamento
    {
        private decimal precoInicial = 5;   // Valor fixo de entrada
        private decimal precoPorHora = 2;   // Valor por hora
        private List<string> veiculos = new List<string>();

        public void AdicionarVeiculo()
        {
            Console.WriteLine("Digite a placa do veículo para estacionar:");
            string placa = Console.ReadLine().ToUpper();
            veiculos.Add(placa);
            Console.WriteLine($"Veículo {placa} estacionado com sucesso!");
        }

        public void RemoverVeiculo()
        {
            Console.WriteLine("Digite a placa do veículo para remover:");
            string placa = Console.ReadLine().ToUpper();

            if (veiculos.Contains(placa))
            {
                Console.WriteLine("Digite a quantidade de horas que o veículo permaneceu estacionado:");
                int horas = int.Parse(Console.ReadLine());

                decimal valorTotal = precoInicial + precoPorHora * horas;
                veiculos.Remove(placa);

                Console.WriteLine($"O veículo {placa} foi removido. Valor total: R$ {valorTotal:F2}");
            }
            else
            {
                Console.WriteLine("Veículo não encontrado!");
            }
        }

        public void ListarVeiculos()
        {
            if (veiculos.Count > 0)
            {
                Console.WriteLine("Veículos estacionados:");
                foreach (var v in veiculos)
                {
                    Console.WriteLine(v);
                }
            }
            else
            {
                Console.WriteLine("Nenhum veículo estacionado.");
            }
        }
    }

    class Program
    {
        static void Main(string[] args)
        {
            Estacionamento estacionamento = new Estacionamento();

            bool exibirMenu = true;
            while (exibirMenu)
            {
                Console.Clear();
                Console.WriteLine("=== Sistema de Estacionamento ===");
                Console.WriteLine("1 - Cadastrar veículo");
                Console.WriteLine("2 - Remover veículo");
                Console.WriteLine("3 - Listar veículos");
                Console.WriteLine("4 - Encerrar");

                switch (Console.ReadLine())
                {
                    case "1":
                        estacionamento.AdicionarVeiculo();
                        break;
                    case "2":
                        estacionamento.RemoverVeiculo();
                        break;
                    case "3":
                        estacionamento.ListarVeiculos();
                        break;
                    case "4":
                        exibirMenu = false;
                        break;
                    default:
                        Console.WriteLine("Opção inválida!");
                        break;
                }

                Console.WriteLine("Pressione ENTER para continuar...");
                Console.ReadLine();
            }

            Console.WriteLine("Sistema encerrado!");
        }
    }
}

Principais pontos do código:

Classe Estacionamento

Contém os atributos:

precoInicial: valor fixo cobrado na entrada.

precoPorHora: valor cobrado por hora de permanência.

veiculos: lista que armazena as placas dos veículos estacionados.

Métodos:

AdicionarVeiculo(): cadastra um veículo pela placa.

RemoverVeiculo(): remove um veículo, solicita o tempo estacionado e calcula o valor total.

ListarVeiculos(): exibe todos os veículos estacionados no momento.

Classe Program

Contém o método Main(), responsável por exibir o menu interativo do sistema.

O menu oferece as opções de adicionar, remover, listar veículos ou encerrar o programa.
