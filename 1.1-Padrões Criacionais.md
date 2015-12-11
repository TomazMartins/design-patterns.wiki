# Definição
Os **padrões criacionais** são aqueles que possibilitam a **criação**
de objetos, permitindo que o programador não tenha a necessidade de instanciar
os objetos. Esse tipo de padrão viabiliza que o próprio programa decida quais os
objetos devem ser criados para cada caso que surja, adequando-se a situação.

Esse tipo de padrão evita determinados problemas que aparecem no método
tradicional de criação, por meio de um controle maior dessa ação.

Os padrões criacionais possuem **duas características** marcantes:
**encapsular** o conhecimento sobre as classes concretas utilizadas pelo
sistema e **esconder** como essas instâncias de classes concretas são criadas e
combinadas.

# Como Usar
Padrões criacionais tornam a arquitetura do projeto mais fexível. Considere a
aplicação desse tipo de padrão quando:

* A forma como os objetos são criados deve ser independente do todo.
* Há um grupo de objetos que se relacionam e que devem ser usados em conjunto.
* As instâncias da classe são especificados em tempo de execução.

Há ainda outros usos para esse tipo de padrã e que não constam na lista.

# Estrutura Comum dos Padrões Criacionais
A estrutura básica de um padrão criacional segue com pelo menos essa estrutura:
[[images/general_creational_pattern.png]]

# Os Padrões Criacionais
São eles:

* Abstract Factory
* Builder
* Factory Method
* Prototype
* Singleton
