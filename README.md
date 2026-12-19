# Laboratório de Força Bruta com Kali Linux e Medusa

Projeto prático da DIO com a Santander Academy em ambiente isolado (VirtualBox, rede Host-Only) simulando ataques de Força Bruta. Uso exclusivamente educacional.

## Ambiente
- **Origem:** Kali Linux | **Alvo:** Metasploitable 2 (`192.168.56.101`)
- **Ferramentas:** `ping`, `nmap`, `medusa`, `ftp`, `enum4linux`, `smbclient`, DevTools, DVWA

## Cenários Executados

### 0. Reconhecimento
Realizamos um comando `ping -c 3` no IP alvo, para a confirmação que as máquinas virtuais estão se comunicando. Com a confirmação, aplicamos o comando `nmap` nas portas `21,22,23,80,139,445` do alvo e observamos que o protocolo ftp está aberto.

![Reconhecimento](images/01-recon-ping-nmap.PNG)

### 1. FTP (Medusa)
Criação de wordlists simples (`users.txt` e `pass.txt`) simulando dicionários de credenciais, seguida da execução de força bruta no Medusa. Após testar as combinações, a ferramenta identificou a credencial `msfadmin:msfadmin`, então validada manualmente via login direto no serviço FTP.

![Wordlists e comando FTP](images/02-ftp-wordlists-medusa.PNG)
![Resultado FTP](images/03-ftp-medusa-resultado.PNG)
![Login FTP](images/04-ftp-login-validado.PNG)

### 2. DVWA
Inspeção dos campos do formulário do DVWA via DevTools do Firefox, seguida da execução de força bruta com o módulo `http` do Medusa. A varredura identificou a credencial `admin:password`, validada com sucesso por meio do acesso administrativo à aplicação em nível de segurança alto.

![DevTools POST](images/05-dvwa-devtools.PNG)
![Comando Medusa HTTP](images/06-dvwa-medusa-comando.PNG)
![Resultado HTTP](images/07-dvwa-medusa-resultados.PNG)
![Login DVWA](images/08-dvwa-login.PNG)
![Acesso DVWA validado](images/09-dvwa-sucesso.PNG)

### 3. SMB (Enumeração e Password Spraying)
Enumeração completa do alvo com `enum4linux -a 192.168.56.101 | tee enum4_output.txt`, exibindo a saída no terminal e salvando uma cópia em `enum4_output.txt`. A partir dos usuários identificados, criamos uma wordlist de usuários SMB e outra de senhas para executar um *password spraying* com o módulo `smbnt` do Medusa. O ataque identificou a credencial `msfadmin:msfadmin` com acesso a `ADMIN$`, validada manualmente via `smbclient -L`.

![enum4linux início](images/10-smb-enum4linux-inicio.PNG)
![enum4linux detalhes](images/11-smb-enum4linux-detalhes.PNG)
![enum4linux SID](images/12-smb-enum4linux-sid.PNG)
![enum4linux usuários](images/13-smb-enum4linux-usuarios.PNG)
![Wordlists SMB](images/14-smb-wordlists-spray.PNG)
![Spraying SMB](images/15-smb-medusa-spraying.PNG)
![smbclient](images/16-smb-smbclient-validacao.PNG)

## Mitigações
- Senhas fortes, troca de credenciais padrão e MFA.
- Bloqueio temporário após tentativas falhas e proteção anti-automação no login.
- Usar SFTP em vez de FTP, restringir SMB e monitorar alertas de login no SIEM. 
