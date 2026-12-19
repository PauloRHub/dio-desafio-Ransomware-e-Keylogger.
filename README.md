# Simulação de Malwares em python 
Simulação em ambiente controlado VS Code para o projeto de desafio
## Ransomware Simulado
- Funções dentro do Script:
Importações
- `from cryptography.fernet import Fernet`: Importa a classe Fernet, usada para gerar chaves e realizar criptografia simétrica segura.
- `import os`: Importa o módulo padrão do sistema operacional para navegar por pastas e manipular caminhos de arquivos.
1. Gerar e salvar a chave:
- `Fernet.generate_key()`: Cria uma chave criptográfica aleatória e única.
- `open("chave.key", "wb")`: Cria o arquivo chave.key no modo de escrita binária (wb).
- `chave_file.write(chave)`: Grava a chave gerada dentro do arquivo.
2. Carregar a chave (carregar_chave)
- `open("chave.key", "rb").read()`: Abre o arquivo chave.key em modo de leitura binária (rb) e retorna o conteúdo da chave para uso na memória.
3. Criptografar arquivo (criptografar_arquivo)
- `Fernet(chave)`: Inicializa o objeto de criptografia carregando a chave fornecida.
- `open(arquivo, "rb") e file.read()`: Abre o arquivo alvo em modo binário e lê todo o seu conteúdo original.
- `f.encrypt(dados)`: Transforma os bytes originais do arquivo em dados criptografados ilegíveis.
- `open(arquivo, "wb") e file.write(...)`: Reabre o arquivo original em modo de escrita binária e substitui seu conteúdo pelos dados criptografados.
4. Listar arquivos (encontrar_arquivos)
- `os.walk(diretorio)`: Percorre recursivamente o diretório especificado (test_files) e todas as suas subpastas, retornando a raiz, subpastas e nomes de arquivos.
- `os.path.join(raiz, nome)`: Une o caminho da pasta ao nome do arquivo para formar o caminho completo correto.
- `if nome != ... and not nome.endswith(".key")`: Filtra a busca para evitar que o próprio script ou o arquivo da chave sejam criptografados.
- `lista.append(caminho)`: Adiciona o caminho do arquivo válido à lista de alvos.
5. Mensagem de aviso (criar_mensagem_resgate)
- `open("RESGATE.txt", "w")`: Cria um arquivo de texto comum (w) no diretório atual.
- `f.write(...)`: Escreve as linhas de texto simulando uma nota de instrução dentro do arquivo.
6. Execução principal (main)
- `gerar_chave() e carregar_chave()`: Cria a chave e a carrega em uma variável.
- `encontrar_arquivos("test_files")`: Mapeia todos os arquivos dentro da pasta de teste test_files.
- `for arquivo in arquivos:`: Percorre a lista encontrada, aplicando a função criptografar_arquivo em cada item.
- `if __name__ == "__main__":`: Garante que a função main() só seja executada se o arquivo for rodado diretamente no terminal
- Resultado: ![Ransomware](<ransomware/test_files/imagem de resultado de ransomware.png>)
## Keylogger Simulado
1. Captura de teclas com pynput
- `keyboard.Listener(on_press=on_press)` cria um "ouvinte" do sistema operacional para eventos de teclado e mantém o processo vivo com `listener.join()`.
- A função `on_press(key)` tenta ler `key.char` para caracteres normais (letras, números, símbolos).
- Quando é tecla especial (que não tem `.char`, caindo no `except AttributeError`), ela trata manualmente espaço `(" ")`, Enter `("\n")` e ignora modificadores como `Ctrl` ou `Shift`.
2. Envio automático por e-mail com smtplib e Timer
- `enviar_email()` verifica se há algo em `log`, monta a mensagem com `MIMEText`, abre conexão com `smtp.gmail.com` na porta `587`, ativa criptografia TLS (`starttls()`), autentica com `login(...)` e envia com `send_message(msg)`.
- Só depois zera `log = ""` e agenda a próxima execução com `Timer(60, enviar_email).start()` (criando uma nova thread a cada ciclo).
- Resultado: ![KEYLOGGER1](<KEYLOGGER1/imagem do resultado de exportação de dados.png>)
### Reflexão sobre Defesa e Mitigação
#### Como se proteger na prática:
- Antivírus / EDR (detectam comportamentos suspeitos como criptografia em massa ou captura de teclado);
- Firewall (bloqueia conexões de saída não autorizadas, como o envio de e-mail do keylogger);
- Sandboxing (rodar arquivos desconhecidos em ambiente isolado);
- Backup offline (regra 3-2-1) contra Ransomware;
- Conscientização do usuário (não abrir anexos/links suspeitos).
### Mitigação:
- Use gerenciadores de senhas com preenchimento automático (autofill): Evita digitar senhas manualmente no teclado, neutralizando a captura tecla a tecla.
- Ative MFA resistente a phishing (passkeys / FIDO2 / autenticador): Mesmo que uma senha seja capturada, o atacante não consegue entrar sem o segundo fator.
- Isolamento imediato: Desconecte o equipamento infectado da rede (cabo/Wi-Fi), mas evite desligá-lo bruscamente antes da triagem se houver equipe de resposta analisando memória ou chaves temporárias.
- Plano de resposta a incidentes (IRP): Tenha um passo a passo documentado para revogar credenciais comprometidas, limpar sistemas afetados e restaurar a partir dos backups limpos.
## Tecnologia Utilizadas
- Python, bibliotecas cryptography e pynput, VS Code.
