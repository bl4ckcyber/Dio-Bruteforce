# Dio-Bruteforce
Desafio Dio 

# Desafio: Ataque Brute Force de Senhas com Medusa e Kali Linux

## Introdução
Este repositório documenta o processo de configuração e execução de um ataque de brute force em senhas usando a ferramenta Medusa no Kali Linux, direcionado a uma aplicação vulnerável como o DVWA (Damn Vulnerable Web Application). O objetivo é educacional, demonstrando conceitos de segurança cibernética em um ambiente controlado e legal. **IMPORTANTE: Nunca use essas técnicas em sistemas reais sem autorização explícita, pois isso pode ser ilegal.**

Este projeto segue as instruções do desafio, incluindo assistir às vídeo-aulas (que fornecem o contexto teórico) e criar artefatos relevantes.

## Pré-requisitos
- Kali Linux instalado (versão recente, disponível no site oficial).
- DVWA configurado em um ambiente local (usando Docker ou uma VM como o Metasploitable).
- Ferramentas instaladas: Nmap (para varredura inicial), Medusa (para brute force).
- Wordlists: Use listas públicas como rockyou.txt (disponível em repositórios de segurança).

## Passos de Configuração (Alto Nível)
1. **Instalação do Ambiente**:
   - Baixe e instale o Kali Linux a partir do site oficial.
   - Configure o DVWA: Clone o repositório do GitHub do DVWA, configure um servidor web (como Apache + PHP + MySQL) e defina o nível de segurança para "low" para testes.

2. **Varredura Inicial com Nmap**:
   - Use o Nmap para identificar serviços abertos no alvo (ex: portas HTTP/HTTPS).
   - Exemplo de comando de alto nível: Varra o host local para encontrar portas relacionadas a web services. Isso ajuda a confirmar que o DVWA está rodando.

3. **Preparação para Brute Force**:
   - Baixe ou crie wordlists (ex: listas de senhas comuns).
   - Identifique o endpoint de login do DVWA (geralmente /login.php).

4. **Execução do Ataque com Medusa**:
   - Medusa é uma ferramenta de brute force paralela para protocolos remotos.
   - Configure parâmetros como host, porta, módulo (ex: HTTP), usuário e wordlist.
   - Execute em um ambiente de teste para simular a quebra de senhas fracas.
   - Observação: Em um cenário real de aprendizado, isso demonstra a importância de senhas fortes e proteções como rate limiting.

5. **Análise de Resultados**:
   - Registre sucessos/falhas.
   - Discuta mitigacoes: Use autenticação de dois fatores, CAPTCHA e monitoramento de logs.

## Arquivos Incluídos
- **wordlists/exemplo_wordlist.txt**: Uma lista pequena de senhas de teste (ex: admin, password, 123456).
- **scripts/brute_force_exemplo.sh**: Script shell de exemplo para automação (alto nível).
- **configuracoes/dvwa_config.php**: Exemplo de configuração do DVWA (edite com caution).
- **images/**: Capturas de tela (ex: nmap_scan.png, medusa_output.png) – adicione as suas.

## Lições Aprendidas
- Brute force é eficaz contra senhas fracas, mas ineficiente contra fortes.
- Sempre priorize ética: Use apenas em ambientes de lab.
- Referências: Consulte as documentações oficiais fornecidas no desafio.

## Referências
- Kali Linux: https://www.kali.org/
- DVWA: https://dvwa.co.uk/
- Medusa: https://github.com/jmk-foofus/medusa
- Nmap: https://nmap.org/
- GitHub Guides: https://docs.github.com/

Obrigado pelo desafio! Isso reforça conceitos de pentesting ético.
