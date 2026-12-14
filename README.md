# Simulando-ataque-com-Medusa-e-Kali-Linux
Simulando ataque com Medusa e Kali Linux

Neste laboratório prático, utilizei o Kali Linux e a ferramenta Medusa para simular ataques de quebra de credenciais por tentativa e erro contra serviços de transferência de arquivos (FTP), aplicações web (HTTP) e compartilhamento de rede (SMB).

A força bruta é uma técnica clássica de segurança ofensiva baseada na testagem repetitiva e automatizada de combinações — sejam senhas, chaves criptográficas ou diretórios ocultos — até localizar um valor válido. Apesar de antiga, continua sendo eficiente quando os alvos utilizam senhas previsíveis ou fracas.

Entre as principais abordagens dessa técnica, destacam-se:

Tentativa manual ou básica: Consiste em testar combinações óbvias de forma direta ou intuitiva, como sequências numéricas (123456), palavras comuns (senha) ou datas de nascimento. É uma tática simples, mas ainda perigosa frente a credenciais muito fáceis de deduzir.

Ataque de dicionário: Emprega listas pré-compiladas de palavras, nomes, termos técnicos e expressões frequentes para agilizar a descoberta de senhas em vez de gerar combinações aleatórias do zero.

Ataque híbrido: Une o uso de listas de palavras com regras de mutação, acrescentando sufixos numéricos (como senha123), capitalizando letras (Senha123) ou substituindo caracteres por símbolos e números semelhantes (s3nha).

Password spraying (pulverização de senhas): Inverte a lógica convencional ao testar poucas senhas amplamente usadas (como password123) em um grande número de usuários diferentes, reduzindo a chance de acionar bloqueios automáticos por excesso de falhas em uma mesma conta.

Força bruta reversa: Parte de uma ou mais senhas já conhecidas — frequentemente oriundas de vazamentos anteriores — e as testa contra diversos nomes de usuário até encontrar contas que compartilhem aquela credencial.
