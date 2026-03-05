# Diagrama UML: Empresa e Funcionários - POO 🏢

Este projeto é uma aplicação de linha de comando desenvolvida em **JavaScript** com o objetivo de fixar os conceitos de **Programação Orientada a Objetos (POO)** através da implementação prática de um diagrama de classes UML.

## 🚀 Tecnologias e Conceitos Aplicados

Neste repositório, foram aplicados os seguintes conceitos:

* **Implementação de UML:** Tradução visual de um diagrama de classes estruturado diretamente para o código-fonte.
* **Associação e Composição de Classes:** Criação de objetos complexos que recebem outros objetos como atributos (ex: `Empresa` contendo instâncias de `Endereco` e um array de objetos `Funcionario`).
* **Single Responsibility (Responsabilidade Única):** Criação da classe `Descritor`, cuja única responsabilidade é processar e formatar a exibição dos dados no terminal.
* **Módulos ES6:** Uso de `export default` e `import` para garantir que cada entidade do sistema viva em seu próprio arquivo.

## 📂 Estrutura do Projeto

O projeto foi modularizado para refletir fielmente o diagrama UML proposto:

1.  `telefone.js`: Molde para os dados de contato.
2.  `endereco.js`: Molde para os dados de localização estruturada.
3.  `funcionario.js`: Classe representando os funcionários (composição com Endereço e Telefone).
4.  `empresa.js`: Classe principal que congrega os dados da companhia, associando Endereço, Telefones e a lista de Funcionários.
5.  `descritorEmpresa.js`: Classe encarregada de ler a instância da empresa e gerar a saída no console exatamente como requisitado.
6.  `index.js`: Arquivo de inicialização que instancia os objetos, monta os relacionamentos e executa a descrição.

## ⚙️ Como Executar

**Pré-requisitos:** Você precisará ter o [Node.js](https://nodejs.org/) instalado em sua máquina.

1. Faça o clone deste repositório:
   git clone https://github.com/tirolasca/RI-5.git

2. Acesse a pasta do projeto:

   cd RI-5

3. Certifique-se de que existe um arquivo package.json na raiz com a configuração de módulos:

   {
  "type": "module"
}

4. Execute o arquivo principal no Node:

   node index.js
