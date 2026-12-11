# Mapa do Metrô

Projeto desenvolvido em **React**, **Vite** e **Bootstrap**.

Este guia explica como preparar o ambiente, baixar o código do GitHub e executar o projeto localmente na sua máquina.

---

## Pré-requisitos

Antes de começar, você precisará ter instalado no seu computador:
1. **Git** (para clonar o repositório)
2. **Node.js** (que já inclui o **npm**, o gerenciador de pacotes)
3. Um editor de código (recomendado: **VS Code**)

---

## Passo 1: Instalar o Node.js e o Git

Se você ainda não tem essas ferramentas instaladas:

1. **Node.js:**
   * Acesse o site oficial: [https://nodejs.org/](https://nodejs.org/)
   * Baixe e instale a versão **LTS** (recomendada), avançando nas opções padrão da instalação.
2. **Git:**
   * Acesse: [https://git-scm.com/](https://git-scm.com/) e instale a versão para o seu sistema operacional (Windows/Mac/Linux).

### Verificando a instalação
Abra o terminal (ou o terminal integrado do VS Code) e execute os comandos abaixo para confirmar que tudo foi instalado corretamente:

```bash
node -v
npm -v
git --version
```
*(Todos os comandos devem retornar um número de versão).*

> **⚠️ Nota para usuários de Windows (Erro no PowerShell):**
> Caso apareça um erro vermelho dizendo que *"a execução de scripts foi desabilitada neste sistema"* ao rodar comandos `npm`, execute o comando abaixo no PowerShell uma única vez e confirme digitando **`S`** (Sim):
> ```powershell
> Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
> ```

---

## Passo 2: Clonar o projeto do GitHub

1. No terminal, navegue até a pasta onde você costuma salvar seus projetos (exemplo):
   ```bash
   cd Documentos
   ```

2. Clone o repositório usando o link do GitHub (substitua `<URL_DO_REPOSITORIO>` pelo link real do projeto):
   ```bash
   git clone <URL_DO_REPOSITORIO>
   ```

3. Entre na pasta do projeto que acabou de ser baixada:
   ```bash
   cd mapa-metro
   ```

---

## Passo 3: Instalar as dependências do projeto

Como a pasta `node_modules` não é enviada para o GitHub, você precisa baixar os pacotes do projeto (React, Vite, Bootstrap, etc.) rodando um único comando dentro da pasta do projeto:

```bash
npm install
```
*Aguarde alguns instantes até o término do download de todas as bibliotecas.*

---

## Passo 4: Rodar o projeto

Com as dependências instaladas, inicie o servidor local de desenvolvimento:

```bash
npm run dev
```

O terminal exibirá um endereço local (geralmente **`http://localhost:5173/`**).  
Segure a tecla **`Ctrl`** e clique no link (ou copie e cole no seu navegador) para visualizar a aplicação rodando.

*(Para parar o servidor no terminal a qualquer momento, pressione `Ctrl + C`).*

---

## Dica para o dia a dia (Git)

Sempre que for continuar trabalhando no projeto, lembre-se de puxar as atualizações mais recentes antes de começar:

```bash
git pull origin main
```
*(Caso novas bibliotecas tenham sido adicionadas ao projeto, rode `npm install` novamente).*