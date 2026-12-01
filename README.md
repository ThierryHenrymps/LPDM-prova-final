# Lista de Compras

Um aplicativo Android simples desenvolvido em Kotlin e Jetpack Compose que permite gerenciar uma lista de compras.
O usuário pode adicionar novos itens digitando o nome no campo de texto e visualizar a quantidade atualizada de itens em tempo real.
Cada item é exibido em um card rolável e pode ser removido individualmente da lista.

## Tecnologias Usadas

- **Linguagem:** Kotlin
- **UI Framework:** Jetpack Compose (Material 3)
- **IDE:** Android Studio (Ladybug / 2024.2+)
- **Testes:** JUnit 4

## Como Executar o App

1. Abra o projeto no Android Studio.
2. Aguarde a sincronização do Gradle (Gradle Sync).
3. Selecione um dispositivo emulado (AVD) ou conecte um dispositivo físico Android.
4. Clique no botão **Run 'app'** (ou pressione `Shift + F10`).

## Como Rodar os Testes

1. No painel Project do Android Studio, navegue até `app/src/test/java/com/henry/lpdm_prova_final/`.
2. Clique com o botão direito em `MensagemDoContadorTest` e selecione **Run 'MensagemDoContadorTest'**.
3. Alternativamente, execute o comando Gradle no terminal:
   ```bash
   ./gradlew test
   ```

## Informações do Aluno

- **Aluno:** Thierry Henry Moreira Pimenta Silva
- **Disciplina:** Laboratorio de Programacao para Dispositivos Moveis
- **Turma:** 3º Periodo
