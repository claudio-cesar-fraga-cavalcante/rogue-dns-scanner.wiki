# Rogue DNS Scanner

Rogue DNS Scanner é um programa concebido para varrer automaticamente a Internet em busca de servidores DNS, verificar seu comportamento e identificar aqueles que respondem incorretamente para um domínio específico — caracterizando possível sequestro de DNS, envenenamento de cache, mau funcionamento ou uso malicioso.

**Ele executa quatro funções principais:**

1. Varredura massiva para descobertas de servidores DNS públicos.

2. Testes de resolução verificando se os servidores respondem para um host alvo.

3. Validação da resposta comparando o IP retornado com o IP legítimo esperado.

4. Classificação e geolocalização de DNS suspeitos, incluindo metadados e plotagem em mapa.

O programa foi concebido para atender:

* Pesquisadores em segurança da informação,

* Profissionais de redes,

* Analistas SOC,

* Estudantes de Computação com foco em segurança,

* Professores de disciplinas de redes, protocolos e cyber security.

A natureza do programa é uma ferramenta utilitária em desenvolvimento ativo, com foco em automação e coleta confiável de evidências.

🔴 Ressalvas

Resultados dependem da qualidade das fontes de IPs e bases geográficas.

Falsos positivos são possíveis quando um servidor DNS implementa políticas próprias de resposta.

A ferramenta não executa ações intrusivas — apenas consulta servidores DNS públicos.

# 🎯 Visão de Projeto

Esta seção orienta a intenção original do projeto, seu uso esperado e seu desenvolvimento futuro.

**✅ Cenário Positivo 1**

Ana, analista de cibersegurança, está investigando relatos de usuários que afirmam estar sendo redirecionados a sites falsos. Ela executa o RogueDNSScanner usando uma lista de servidores DNS suspeitos coletados pela equipe.
O programa identifica rapidamente três servidores que retornam IPs incorretos para o domínio em questão, marca-os como “suspeitos”, gera a localização geográfica e envia um relatório visual.
Com isso, Ana consegue acionar o time responsável por isolar o tráfego que passava por esses DNS maliciosos e mitigar o ataque.

**✅ Cenário Positivo 2**

Carlos, estudante de redes, utiliza o RogueDNSScanner para compreender como resoluções DNS funcionam ao redor do mundo.
Ele roda o programa com um domínio de testes e observa que diversos servidores públicos respondem corretamente, enquanto alguns retornam respostas divergentes.
Usando o mapa gerado, Carlos visualiza onde estão os servidores e aprende sobre discrepâncias regionais de DNS, usando a ferramenta como material para um trabalho prático.

**❌ Cenário Negativo 1**

Beatriz tenta usar o RogueDNSScanner para validar servidores DNS internos da empresa.
Porém, tais servidores só respondem para hosts autorizados na VPN.
Quando ela executa o programa externamente, todos são marcados como “não responsivos”.
O problema não é a ferramenta, mas a configuração de acesso interno — que impede medições externas.
Beatriz entende que a ferramenta funciona conforme esperado, mas não é adequada para ambientes privados restritos.

**❌ Cenário Negativo 2**

Um pesquisador tenta usar o RogueDNSScanner para validar comportamento de servidores DNS que utilizam mecanismos avançados de balanceamento ou split-horizon (DNS que responde com IPs diferentes dependendo da origem).
Ao varrer esses servidores, o programa marca vários como suspeitos erroneamente.
Isso acontece porque o scan não considera políticas de split-horizon.
O usuário inicia uma investigação manual para validar os resultados.

# 🛠️ Documentação Técnica do Projeto
1. Requisitos Funcionais e Não Funcionais
Requisitos Funcionais

RF01 — Permitir varrer listas de IPs atrás de servidores DNS ativos.

RF02 — Enviar consultas DNS para um host alvo.

RF03 — Avaliar se a resposta corresponde ao IP legítimo.

RF04 — Gerar lista de DNS suspeitos com detalhes.

RF05 — Coletar metadados públicos (ex.: ASN, owner, país).

RF06 — Plotar os resultados em mapa.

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
