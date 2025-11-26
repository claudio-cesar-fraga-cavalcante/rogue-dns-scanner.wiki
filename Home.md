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