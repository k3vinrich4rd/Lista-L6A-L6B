# Lista 6A e 6B — abstração e interface
> 📘 Repositório de estudo · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

Trabalhando com novos conceitos de POO (Abstração e Interface) 

LISTA DE EXERCÍCIOS 006A - Entregar

Modele as classes referentes aos funcionários de uma universidade, que serão os professores, coordenadores e funcionários administrativos.
Os atributos comuns de todos os funcionários são: Nome, CPF, número de registro, órgão de lotação e salário.
Os professores possuem os atributos: Nível de graduação, disciplina ministrada , quantidade de alunos e quantidade de turmas.
Os coordenadores possuem os atributos: ProfessoresSupervisionados
Os funcionários administrativos possuem os atributos: Função Administrativa e Senioridade.
Implemente, além dos getters e setters e os construtores, os seguintes métodos:
aumentoSalario: para todos menos os coordenadores aumenta o salário em 10% e para os coordenadores o aumento é de 5%.
adicionaTurma: para os professores.
adicionaProfessor (para os coordenadores): Para adicionar um professor na lista de professores supervisionados.

LEVEL UP
Crie uma classe turma, que se tornará uma caraterística dos professores por meio de composição.
Limite a quantidade de professores supervisionados na classe coordenador.



LISTA DE EXERCÍCIOS 006B - Entregar

1 - Faça um programa que calcule a área de uma figura geométrica. Aceite quatro tipos de figura geométrica: quadrado, retângulo, triângulo e círculo. Use herança, classe l6babstrata e polimorfismo.
2 - Modifique o exercício anterior para utilizar a interface FiguraGeometrica.

## O que pratiquei aqui
- Herança entre funcionários (`Professor`, `Coordenador`, `FuncionariosAdministrativos`)
- Classe abstrata e interface de cálculo de área (`CalculoAreaGeo` com `Circulo`, `Quadrado`, `Retangulo`, `Triangulo`)
- Pacotes `l6a` e `l6babstrata`

## Stack
- Java · projeto IntelliJ (sem Maven/Gradle)

## Como rodar
Sem build: abra a pasta no IntelliJ e rode `src/l6a/Main.java`.

## Por onde começar a ler
- [`src/l6a/Funcionarios.java`](src/l6a/Funcionarios.java) — classe base
- [`src/l6babstrata/CalculoAreaGeo.java`](src/l6babstrata/CalculoAreaGeo.java) — contrato de área
- [`src/l6a/Main.java`](src/l6a/Main.java) — exemplo executável

## O que eu faria diferente hoje
- Testar o cálculo das áreas com JUnit 5.
- Usar `sealed interface` para as formas.
