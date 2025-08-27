# 📱 Desafio POO - Modelagem e Diagramação de um iPhone

Este projeto faz parte do desafio de **Programação Orientada a Objetos (POO)** da DIO, que consiste em modelar e diagramar o componente **iPhone**, considerando suas principais funcionalidades:

- **Reprodutor Musical**
- **Aparelho Telefônico**
- **Navegador na Internet**

---

## 🎯 Objetivo
- Criar um **diagrama UML** representando as funcionalidades.
- Implementar as **classes e interfaces** em Java (opcional).
- Submeter o repositório no GitHub com o resultado.

---

## 🔎 Funcionalidades Modeladas

### Reprodutor Musical
- `tocar()`
- `pausar()`
- `selecionarMusica(String musica)`

### Aparelho Telefônico
- `ligar(String numero)`
- `atender()`
- `iniciarCorreioVoz()`

### Navegador na Internet
- `exibirPagina(String url)`
- `adicionarNovaAba()`
- `atualizarPagina()`

---

## 📊 Diagrama UML (Mermaid)

```mermaid
classDiagram
    class ReprodutorMusical {
        +tocar()
        +pausar()
        +selecionarMusica(String musica)
    }

    class AparelhoTelefonico {
        +ligar(String numero)
        +atender()
        +iniciarCorreioVoz()
    }

    class NavegadorInternet {
        +exibirPagina(String url)
        +adicionarNovaAba()
        +atualizarPagina()
    }

    class iPhone {
    }

    ReprodutorMusical <|.. iPhone
    AparelhoTelefonico <|.. iPhone
    NavegadorInternet <|.. iPhone
