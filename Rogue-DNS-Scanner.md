# Breve Descrição

Esta ferramenta realiza a monitoração de servidores DNS buscando identificar registros suspeitos. Ele foi concebido primariamente para atender profissionais especializados em segurança da informação, administradores de rede, estudantes de Computação com foco em segurança, professores de disciplinas de redes, protocolos e cyber security.  

A natureza do programa é uma ferramenta utilitária em desenvolvimento ativo, com foco em automação e coleta confiável de evidências.

**Ele oferece duas funções específicas e relevantes:**

1. discovery: Criação, organização e manutenção de listas iniciais de servidores DNS ativos em uma rede local (varredura de faixas de IP utilizando multithreading).
2. monitor: Busca e recuperação de evidências de comportamento malicioso (DNS forging ou phishing), comparando respostas DNS com listas de IPs legítimos pré-cadastrados, e baixando o conteúdo HTML dos sites suspeitos como artefato de investigação.

**Ressalvas de Uso:** O programa depende de arquivos de configuração específicos (lista_ip_dns.txt, listafqdn.txt, ips_excepcionalizar.txt) localizados no diretório input/ para a função de monitoramento funcionar corretamente. A funcionalidade de envio de e-mail requer configuração manual das credenciais SMTP no código (dns_monitor.py) e pode falhar dependendo das configurações de segurança do provedor (e.g., Gmail).

**Ressalvas**

Resultados dependem da qualidade das fontes de IPs e bases geográficas.

Falsos positivos são possíveis quando um servidor DNS implementa políticas próprias de resposta.

A ferramenta não executa ações intrusivas — apenas consulta servidores DNS públicos.

# Visão de Projeto

Esta seção orienta a intenção original do projeto, seu uso esperado e seu desenvolvimento futuro.

## Cenário Positivo 1

Ana, analista de cibersegurança, está investigando relatos de usuários que afirmam estar sendo redirecionados a sites falsos. Ela executa o Rogue DNS Scanner usando uma lista de servidores DNS suspeitos coletados pela equipe.
O programa identifica rapidamente três servidores que retornam IPs incorretos para o domínio em questão. Com isso, Ana consegue acionar o time responsável por isolar o tráfego que passava por esses DNS maliciosos e mitigar o ataque.

## Cenário Positivo 2

Carlos, estudante de redes, utiliza o Rogue DNS Scanner para compreender como resoluções DNS funcionam ao redor do mundo.
Ele roda o programa com um domínio de testes e observa que diversos servidores públicos respondem corretamente, enquanto alguns retornam respostas divergentes.
A partir dos endereços IPs, Carlos gera um mapa geográfico e visualiza onde aproximadamente estão os servidores e aprende sobre discrepâncias regionais de DNS, usando a ferramenta como material para um trabalho prático.

## Cenário Negativo 1

Beatriz tenta usar o Rogue DNS Scanner para validar servidores DNS internos da empresa.
Porém, tais servidores só respondem para hosts autorizados na VPN.
Quando ela executa o programa externamente, todos são marcados como “não responsivos”.
O problema não é a ferramenta, mas a configuração de acesso interno — que impede medições externas.
Beatriz entende que a ferramenta funciona conforme esperado, mas não é adequada para ambientes privados restritos.

## Cenário Negativo 2

Carla tenta escanear uma rede muito grande e congestionada (uma /8 completa) usando a função discovery. Devido à alta latência e ao grande número de threads simultâneas, o conf_dns.timeout de 1 segundo configurado no código dns_discovery.py é atingido frequentemente, mesmo para servidores DNS válidos que estão apenas lentos. O arquivo CSV final (dns_discovery_network_10.csv) acaba listando vários servidores como TIMEOUT ou simplesmente os ignora (usando continue no tratamento de exceção), subestimando o número real de servidores ativos. A ferramenta funcionou conforme projetado dentro de seu timeout agressivo, mas falhou em fornecer uma lista 100% completa para aquela condição de rede específica.

# Documentação Técnica do Projeto
1. Requisitos Funcionais e Não Funcionais

**Requisitos Funcionais**  

RF1: O software deve permitir a varredura de uma faixa de rede IPv4 (/16) para identificar hosts que respondem a consultas DNS.

RF2: O software deve ler a partir de um arquivo de texto (lista_ip_dns.txt) uma lista de IPs de servidores DNS a serem monitorados.

RF3: O software deve ler a partir de um arquivo de texto (listafqdn.txt) uma lista de FQDNs e seus IPs legítimos esperados.

RF4: O software deve comparar a resposta de um servidor DNS monitorado com a lista de IPs legítimos para um dado FQDN.

RF5: Em caso de divergência (IP forjado), o software deve registrar o evento e tentar baixar a página HTML do IP suspeito como evidência.

RF6: O software deve gravar resultados de discovery em arquivos CSV e resultados de monitor em arquivos TXT/HTML organizados por data e FQDN.

RF7: O software deve, opcionalmente, enviar um e-mail de alerta contendo os resultados das validações.

**Requisitos Não Funcionais**  

RNF1: A varredura de descoberta e o monitoramento devem utilizar multithreading para processamento paralelo eficiente.

RNF2: O software deve gerenciar acessos concorrentes a arquivos de saída usando threading.Lock() para evitar corrupção de dados.

RNF3: O software deve fornecer uma interface de linha de comando (CLI) unificada e amigável (cli.py).

RNF4: O software deve ser executável em sistemas operacionais que suportam Python 3 e as bibliotecas dnspython, requests, uv, etc.

RNF05 — Deve executar em Python 3.12+ com uv.

# 2. Modelo Funcional

**Fluxo básico:**

[Entrada de IPs] → [Teste de Resposta DNS] → [Validação] → [Obter Evidências] → [Gerar Relatório] → [Enviar Email]


# Manual de Utilização para Usuários Contemplados  

Este manual descreve como realizar as tarefas básicas usando a CLI unificada.

**Tarefa A — Executar a Descoberta de Servidores DNS**  

Guia de Instruções

Passo 1: Certifique-se de que o ambiente Python esteja configurado e as dependências instaladas (usando uv sync).  
Passo 2: Abra o terminal na raiz do projeto.  
Passo 3: Execute o comando especificando o subcomando discovery e o argumento -r ou --rede seguido pelo primeiro octeto desejado:  

$ uv run python cli.py discovery --rede 200

Passo 4: Aguarde a execução. O processo é multi-threaded e pode levar tempo dependendo do tamanho da rede (/16) e da velocidade da sua conexão. A saída no console mostrará o progresso.  

Passo 5: O resultado será salvo em discovery_dns/dns_discovery_network_192.csv.  

**Exceções ou potenciais problemas:**  

Se [Condição Prevista: Muitos IPs não aparecem no CSV final ou o processo é muito lento]

- É porque: A rede está congestionada ou o timeout de 1 segundo definido no código (dns_discovery.py) é muito curto para a latência da rede. Atualmente, não há um argumento CLI para ajustar este timeout; o código fonte precisaria ser alterado.  

**Tarefa B — Executar o Monitoramento de DNS em buscas de servidores suspeitos**  

Passo 1: Certifique-se de que os arquivos de entrada necessários existam no diretório input/: lista_ip_dns.txt (lista de IPs a verificar), listafqdn.txt (FQDNs legítimos e seus IPs), e opcionalmente ips_excepcionalizar.txt.
Passo 2: Abra o terminal na raiz do projeto.
Passo 3: Execute o comando monitor. Você pode ajustar a quantidade de threads (-p), timeout (-t), e lifetime (-l) se necessário (valores padrão são 100, 2s e 2s, respectivamente):  

$ uv run python cli.py monitor -p 200 -t 3

Passo 4: Acompanhe o progresso no console. O programa criará um diretório em result_monitor/<data_atual>/ e armazenará os resultados lá.  

**Exceções ou potenciais problemas:**  

Se [Condição Prevista: O monitoramento falha com erro de arquivo não encontrado]  

- É porque: Um dos arquivos requeridos (lista_ip_dns.txt ou listafqdn.txt) está faltando no diretório input/. Verifique a existência e o nome exato dos arquivos.  

Se [Condição Prevista: A função de e-mail exibe "Falha no envio do e-mail"]    

- É porque: As credenciais SMTP no dns_monitor.py não foram configuradas corretamente ou o servidor SMTP (ex: Gmail) bloqueou o acesso por razões de segurança. O usuário deve revisar o código e as configurações de segurança da conta de e-mail.