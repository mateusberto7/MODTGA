# Better MC 4 — Instalação e Configuração

**Pré-requisito:** SKLauncher instalado.

---

## Parte 1 — Instalar o Modpack

### Passo 1 — Baixar o arquivo
**[Clique aqui para baixar o BMC4-PTBR.zip](https://github.com/mateusberto7/MODTGA/releases/download/v1.2/BMC4-PTBR.zip)**

### Passo 2 — Abrir a Biblioteca
Abra o **SKLauncher** e clique em **Biblioteca**.

<img width="191" height="389" alt="Biblioteca no SKLauncher" src="https://github.com/user-attachments/assets/80c44262-9d91-48c5-aebe-52acf6674806" />

### Passo 3 — Importar o Modpack
Clique em **Importar modpack** e selecione o arquivo **`BMC4-PTBR.zip`** que você baixou.

<img width="240" height="178" alt="Importar Modpack no SKLauncher" src="https://github.com/user-attachments/assets/78132ffe-cdc0-4f7e-95a3-7823891d3b87" />

### Passo 4 — Concluir
Aguarde a importação terminar.

---

## Parte 2 — Configurar Antes de Jogar

### Passo 5 — Configurar Memória RAM
1. Clique em **Configurações da Instância**.

<img width="1244" height="202" alt="Configurações da Instância" src="https://github.com/user-attachments/assets/fc8caa12-1bcc-4d6e-9be9-d9b7deb4cc98" />

2. Abra a aba **Java e Memória**.

<img width="871" height="514" alt="Java e Memória" src="https://github.com/user-attachments/assets/a9303b57-3be7-4c32-82ac-bc33905c03f2" />

3. Em **Memória Máxima**, defina **`6144 MB`** (ou **`8192 MB`**).
4. Clique em **Guardar alterações**.

### Passo 6 — Adicionar Exclusão no Windows Defender
1. Abra **Segurança do Windows** → **Proteção contra vírus e ameaças** → **Gerenciar configurações**.
2. Role até **Exclusões** → **Adicionar ou remover exclusões**.
3. Clique em **Adicionar uma exclusão** → **Pasta**.
4. Cole o caminho abaixo na barra de endereço e clique em **Selecionar pasta**:

```text
%APPDATA%\.sklauncher
```

### Passo 7 — Configurar o Servidor no Jogo
1. Abra o jogo e clique em **Multijogador**.
2. Selecione o servidor e clique em **Editar**.
3. Altere **Pacotes de Recursos do Servidor** para **`Desativado`**.
4. Clique em **Concluído**.

---

## Referência Rápida

### Comandos de Dragões

| Comando | Ação |
| :--- | :--- |
| `/dragao` *(ou `/chamardragao`)* | Chama seu dragão domado até você |
| `/dragao lista` | Lista seus dragões, dimensão, coordenadas e status |
| `/dragao buscar` | Procura dragões perdidos nos arquivos do mundo |
| `/dragao <numero>` | Chama um dragão específico da lista (ex.: `/dragao 2`) |

### Atalhos no Jogo

| Tecla / Caminho | Ação |
| :--- | :--- |
| `R` | Ver receita do item (JEI) |
| `U` | Ver usos do item (JEI) |
| `A` | Favoritar item (JEI) |
| `L` | Abrir conquistas e progresso de dimensões |
| `M` | Abrir mapa (Xaero's) |
| `Y` | Criar Waypoint |
| `ESC → Opções → Gráficos → Pacotes de Shaders` | Ativar ou trocar shaders |
