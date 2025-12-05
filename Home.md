# Breve Descrição**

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
Requisitos Funcionais

RF01 — Permitir varrer listas de IPs atrás de servidores DNS ativos.

RF02 — Enviar consultas DNS para um host alvo.

RF03 — Avaliar se a resposta corresponde ao IP legítimo.

RF04 — Gerar lista de DNS suspeitos com detalhes.

Requisitos Não Funcionais

RNF01 — O programa deve ser executável em linha de comando.

RNF02 — Deve produzir logs detalhados para auditoria.

RNF03 — Deve operar sem ações intrusivas (somente consultas DNS).

RNF04 — Deve ser modular, permitindo futura expansão.

RNF05 — Deve rodar em Python 3.14+ com uv.

# 2. Arquitetura (Visão Resumida)

📦 RogueDNSScanner
 ├── dns_scanner/
 │   ├── resolver.py          # Testes de resolução
 │   ├── validator.py         # Validação dos IPs
 │   ├── geolocation.py       # Dados de localização
 │   ├── map_generator.py     # Plotagem dos DNS
 │   └── utils.py
 ├── data/
 ├── tests/
 ├── main.py                  # CLI principal
 └── pyproject.toml           # Configuração (uv)

Arquitetura modular baseada em pipelines.

Cada etapa pode ser substituída ou estendida.

Projetado para receber contribuições externas.

# 3. Modelo Funcional

Fluxo básico:

[Entrada de IPs] → [Teste de Resposta DNS] → [Validação] → [Classificação] →
[Geolocalização] → [Mapa / relatório]


# 📖 Manual de Utilização

Cada tarefa está descrita abaixo seguindo o modelo requisitado.

🧭 Tarefa A — Executar uma varredura básica
Guia de Instruções

Para executar uma varredura básica:

Prepare um arquivo dns_list.txt contendo uma lista de servidores DNS (um por linha).

Execute:

uv run python main.py --input dns_list.txt --host exemplo.com

Aguardar o resultado da análise.

Visualizar o arquivo suspects.json gerado.

(Opcional) Gerar o mapa:

uv run python main.py --plot

Exceções e problemas previstos

Se um servidor DNS não responder:

Será marcado como "no_response".

Isso é esperado para IPs que não são realmente DNS.

Se um servidor retornar IP incorreto:

Será classificado como “suspeito”.

Verifique se o servidor utiliza políticas que possam influenciar a resposta.

Se o mapa não gerar:

Verifique dependências instaladas com:

uv pip install -r requirements.txt
