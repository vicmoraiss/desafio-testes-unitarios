# 🧪 DIO - Trilha .NET

## Testes Unitários com C#

Projeto desenvolvido como parte do desafio da trilha **.NET da DIO**, com foco na implementação de testes unitários utilizando **xUnit**.

---

## 📌 Objetivo

Melhorar a qualidade do sistema por meio da implementação de **testes unitários**, garantindo:

* Redução de bugs
* Maior confiabilidade do código
* Facilidade de manutenção
* Segurança em futuras alterações

---

## 🧠 Contexto

O sistema apresentava diversos problemas recorrentes, como:

* Funcionalidades que paravam de funcionar inesperadamente
* Falhas em validações
* Bugs frequentes

Para resolver isso, foi proposta a implementação de testes unitários cobrindo os cenários mais críticos da aplicação, incluindo:

* Casos positivos ✅
* Casos negativos ❌

---

## 🏗️ Estrutura do Projeto

O projeto é dividido em dois principais módulos:

### 🔹 Projeto Console

Responsável pela lógica principal do sistema.

#### 📋 Classe: `ValidacoesLista`

| Método                         | Descrição                                      |
| ------------------------------ | ---------------------------------------------- |
| `RemoverNumerosNegativos`      | Retorna apenas números positivos de uma lista  |
| `ListaContemDeterminadoNumero` | Verifica se um número existe na lista          |
| `MultiplicarNumerosLista`      | Multiplica os elementos da lista por um número |
| `RetornarMaiorNumeroLista`     | Retorna o maior número da lista                |
| `RetornarMenorNumeroLista`     | Retorna o menor número da lista                |

---

#### 🔤 Classe: `ValidacoesString`

| Método                         | Descrição                                          |
| ------------------------------ | -------------------------------------------------- |
| `RetornarQuantidadeCaracteres` | Conta caracteres de um texto                       |
| `ContemCaractere`              | Verifica se um trecho existe no texto              |
| `TextoTerminaCom`              | Verifica se o texto termina com determinado trecho |

---

### 🔹 Projeto de Testes (xUnit)

Responsável por validar o comportamento do sistema.

---

#### 📋 Classe: `ValidacoesListaTests`

| Método de Teste                                 | Objetivo                            |
| ----------------------------------------------- | ----------------------------------- |
| `DeveRemoverNumerosNegativosDeUmaLista`         | Retornar apenas números positivos   |
| `DeveConterONumero9NaLista`                     | Verificar presença do número 9      |
| `NaoDeveConterONumero10NaLista`                 | Garantir ausência do número 10      |
| `DeveMultiplicarOsElementosDaListaPor2`         | Validar multiplicação dos elementos |
| `DeveRetornar9ComoMaiorNumeroDaLista`           | Validar maior número                |
| `DeveRetornarOitoNegativoComoMenorNumeroDaList` | Validar menor número                |

---

#### 🔤 Classe: `ValidacoesStringTests`

| Método de Teste                                    | Objetivo                       |
| -------------------------------------------------- | ------------------------------ |
| `DeveRetornar6QuantidadeCaracteresDaPalavraMatrix` | Contar caracteres corretamente |
| `DeveContemAPalavraQualquerNoTexto`                | Validar presença de palavra    |
| `NaoDeveConterAPalavraTesteNoTexto`                | Validar ausência de palavra    |
| `TextoDeveTerminarComAPalavraProcurado`            | Validar final do texto         |

---

## 📂 Estrutura de Pastas

```
📁 Projeto
 ├── 📁 Console
 │    ├── ValidacoesLista.cs
 │    └── ValidacoesString.cs
 │
 ├── 📁 Testes
 │    ├── ValidacoesListaTests.cs
 │    └── ValidacoesStringTests.cs
 │
 └── 📁 Imagens
      └── projeto.png
```

---

## 🚧 Status do Projeto

⚠️ **Em desenvolvimento**

Os testes ainda estão parcialmente implementados.
Seu desafio é:

👉 Localizar os trechos com `TODO`
👉 Implementar os testes conforme os cenários descritos

---

## 🛠️ Tecnologias Utilizadas

* .NET
* C#
* xUnit

---

## ▶️ Como Executar os Testes

1. Clone o repositório:

```bash
git clone <url-do-repositorio>
```

2. Acesse a pasta do projeto:

```bash
cd desafio-testes-unitarios
```

3. Execute os testes:

```bash
dotnet test
```

---

## 🎯 Resultado Esperado

Ao final da implementação:

* Todos os testes devem passar com sucesso ✅
* O sistema terá maior confiabilidade 🔒
* O código estará mais robusto e validado 💪

---

## 📎 Observação

Este projeto tem como foco o aprendizado de boas práticas em testes unitários e não a complexidade da lógica de negócio.

---
