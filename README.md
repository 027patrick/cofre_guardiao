# 🔐 Guardião — Gerenciador de Senhas

Gerenciador de senhas **offline-first**: o cofre fica criptografado no próprio aparelho, sem depender de um servidor central e sem exigir cadastro ou conta.

**Versão atual:** 2026.8.10 (93) · Android

---

## ✨ Visão geral

- Um só lugar para senhas, cartões, notas e documentos, protegido por uma **Senha Mestre** que só você conhece.
- Tudo é criptografado no aparelho; não há conta no Guardião nem servidor do desenvolvedor guardando seus dados.
- Recursos opcionais, como o backup no Google Drive e o acesso pelo navegador do computador, são ligados por você quando quiser usar.

---

## 📁 Tipos de itens e organização

- **Tipos de item:** 🔐 Login · 💳 Cartão · 📝 Nota segura · 🪪 Identidade
- **Pastas** personalizadas, com ordenação (nome, quantidade de itens ou data) e resumo. Ao excluir uma pasta, os itens dela **não são apagados**: vão para **"Sem Pasta"**.
- **Favoritos** para acesso rápido.
- **Busca** em vários campos ao mesmo tempo.
- **Filtros e ordenação** por tipo, mais recentes, mais antigos ou mais usados.

---

## 🚀 Funcionalidades principais

### 🎲 Gerador de senhas
- Senhas aleatórias, **frases-senha** (passphrase) e **PINs**.
- Opções próprias para cartão: PIN numérico e senha de letras.
- Mostra a força da senha gerada.
- Ao copiar, a área de transferência é **limpa automaticamente** após alguns instantes.

### 🩺 Saúde do Cofre
- Aponta senhas **fracas**, **reutilizadas** e **antigas**.
- Regras ajustáveis e aviso direto no item com problema.

### 🗑️ Lixeira
- Item excluído vai para a Lixeira e pode ser **restaurado**.
- Botão **"Desfazer"** logo após excluir.
- **Prazo de retenção configurável** (7, 30 ou 90 dias, ou nunca apagar automaticamente).

### 📤 Compartilhar
- Compartilhe um ou vários itens escolhidos por você.
- Compartilhe sua chave **Pix** (Copia e Cola ou QR code).

### 👤 Perfil
- Contato, endereço com **busca automática por CEP**, redes sociais, **chave Pix** (validada antes de salvar), foto e título da tela inicial.
- O perfil também vai junto no backup.

### 🎨 Aparência
- Tema **claro**, **escuro** ou **do sistema**.
- **Paletas de cores** para personalizar o app.

### 🧾 Diagnóstico
- Mostra versão, build e o estado das proteções do app, **sem exibir nenhum dado do cofre**.

---

## 💻 Acesso Web Local

Use o cofre no **navegador do computador**, pela **mesma rede Wi-Fi**. O próprio celular serve a página: não há nuvem nem servidor externo no caminho.

- **Pareamento simples:** por **QR code** (o celular lê o QR do navegador, ou o contrário) ou por **código**.
- **No navegador você pode:** listar, buscar e ver itens; criar, editar e excluir; mover itens entre pastas; usar o gerador e ver a **Saúde do Cofre**.
- **Você continua no controle, pelo celular:**
  - lista de **sessões ativas**, com opção de **encerrar** qualquer uma;
  - **aprovação no celular** para ações vindas do navegador (opcional);
  - opção de **dispositivo confiável**, com duração ajustável;
  - bloqueio automático próprio da Web;
  - quando o cofre é bloqueado no celular, as sessões web são encerradas junto.
- A comunicação entre navegador e celular é **criptografada**.

---

## 📦 Backup e restauração

### Exportar e importar
- Gera um **arquivo de backup criptografado**, salvo ou compartilhado por você.
- A **senha do backup é obrigatória**, com confirmação. **Guarde-a bem:** sem ela não há como restaurar o arquivo, e ninguém consegue recuperá-la.
- Na importação, você escolhe **mesclar** com o cofre atual ou **substituir** tudo.
- Funciona **entre aparelhos** e com backups de versões anteriores do app.

### Backup no Google Drive (opcional)
- Vincule sua conta Google e envie o backup **criptografado** para a área privada do app no seu Drive.
- **Manual** ou **automático** (diário, a cada 3 dias ou a cada 7 dias).
- Se um backup automático falhar, o app **avisa**.
- **Restauração** direta, inclusive em outro aparelho.

---

## 🛡️ Segurança e privacidade

### Proteção dos dados
- Criptografia **AES-256-GCM**.
- Senha Mestre protegida com **PBKDF2**, com número de iterações **calibrado para cada aparelho**. O arquivo de backup usa 120.000 iterações.
- Chaves guardadas no **armazenamento seguro do sistema**.

### Proteção de acesso
- **Biometria** para desbloquear (opcional).
- **Confirmação de identidade** (biometria ou Senha Mestre) antes de ações sensíveis, como importar um backup, apagar todos os dados, vincular ou trocar a conta do Drive, restaurar itens protegidos da Lixeira ou parear um navegador.
- **Bloqueio automático** por inatividade e ao sair do app, além do botão **"Bloquear agora"**.
- **Bloqueio temporário** após várias tentativas de senha erradas.
- **Tela de privacidade** que cobre o conteúdo ao alternar entre apps.
- **Proteção contra captura de tela** (opcional).

### Transparência de rede
O cofre é local. Apenas os recursos opcionais usam a rede:

| Recurso | O que é enviado |
|---|---|
| Backup no Google Drive | Somente o **arquivo de backup criptografado**, para a sua conta Google |
| Busca de endereço por CEP | Somente o **CEP**, para o serviço ViaCEP |
| Acesso Web Local | Comunicação criptografada **dentro da sua rede local**, entre o celular e o navegador |

---

## 🧪 Status do projeto

- Versão **2026.8.10 (93)**, em desenvolvimento ativo.
- Ampla suíte de **testes automatizados** cobrindo criptografia, sessão, backup, Lixeira, Acesso Web Local e telas.

---

## 🛠️ Tecnologias

- Flutter e Dart
- Drift (SQLite)
- flutter_secure_storage
- Arquitetura em camadas (dados, domínio e apresentação)

---

## ⚙️ Como executar

> Este repositório é a página pública do projeto. O código-fonte do aplicativo é mantido em repositório privado; os passos abaixo valem quando o código estiver disponível.

```bash
git clone https://github.com/027patrick/cofre_guardiao.git
cd cofre_guardiao
flutter pub get
flutter run --dart-define=GOOGLE_SERVER_CLIENT_ID=<SEU_CLIENT_ID_WEB>.apps.googleusercontent.com
```

O `GOOGLE_SERVER_CLIENT_ID` é necessário **apenas para o backup no Google Drive**. Use o client ID do seu próprio projeto no Google Cloud; sem ele, o restante do app funciona normalmente.

---

## 📌 Roadmap

- [ ] Preenchimento automático de senhas no Android (Autofill)
- [ ] Melhorias contínuas de usabilidade e desempenho

---

## 📸 Telas do aplicativo

### Primeiros passos

| Criar Senha Mestre | Biometria | Home |
|:---:|:---:|:---:|
| <img src="assets/screenshots/1_Senha_Mestre.jpeg" width="230" alt="Criar Senha Mestre"> | <img src="assets/screenshots/2_Biometria.jpeg" width="230" alt="Ativar biometria"> | <img src="assets/screenshots/3_Home.jpeg" width="230" alt="Tela inicial"> |

### Cofre e ferramentas

| Novo item | Filtros | Perfil |
|:---:|:---:|:---:|
| <img src="assets/screenshots/4_Itens.jpeg" width="230" alt="Escolher tipo de item"> | <img src="assets/screenshots/5_Filtro.jpeg" width="230" alt="Filtros e ordenação"> | <img src="assets/screenshots/6_Perfil.jpeg" width="230" alt="Editar perfil"> |

| Gerador | Configurações | Sobre |
|:---:|:---:|:---:|
| <img src="assets/screenshots/7_Gerador.jpeg" width="230" alt="Gerador de senhas"> | <img src="assets/screenshots/8_Configuracao.jpeg" width="230" alt="Configurações"> | <img src="assets/screenshots/10_Sobre.jpeg" width="230" alt="Sobre o app"> |

### Backup

| Exportar cofre | Google Drive |
|:---:|:---:|
| <img src="assets/screenshots/11_Exportar_Cofre.jpeg" width="230" alt="Exportar cofre"> | <img src="assets/screenshots/12_Google_Drive.jpeg" width="230" alt="Backup no Google Drive"> |

### Acesso Web Local — no celular

| Web Local | Parear navegador | Autorizar navegador |
|:---:|:---:|:---:|
| <img src="assets/screenshots/9_Web_local.jpeg" width="230" alt="Configurações da Web Local"> | <img src="assets/screenshots/13_Parear_Navegador.jpeg" width="230" alt="Parear navegador"> | <img src="assets/screenshots/14_Scannear-QR.jpeg" width="230" alt="Autorizar navegador"> |

| Pareamento concluído | Sessões ativas | Dispositivo confiável |
|:---:|:---:|:---:|
| <img src="assets/screenshots/15_Pareamento.jpeg" width="230" alt="Pareamento concluído"> | <img src="assets/screenshots/16_Web_Ativas.jpeg" width="230" alt="Sessões web ativas"> | <img src="assets/screenshots/17_Confiar.jpeg" width="230" alt="Confiar neste navegador"> |

### Acesso Web Local — no navegador

**Pareamento por QR code**

<img src="assets/screenshots/18_QR_Web.png" width="820" alt="Pareamento por QR code no navegador">

**Cofre no navegador**

<img src="assets/screenshots/19_Web_Local.png" width="820" alt="Cofre aberto no navegador">

---

## 🔒 Aviso

Nenhum software é imune a falhas. Use uma Senha Mestre forte e exclusiva, mantenha o aparelho atualizado e guarde a senha do backup em local seguro.
