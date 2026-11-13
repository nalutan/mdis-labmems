# Execução com Docker Compose

São quatro serviços independentes: `frontend`, `api`, `coleta` e
`algorithms_and_data` (atualmente executa o SOM). Não execute `main.py` junto
com o Compose. Ele permanece disponível para o modo local anterior.

## Iniciar

Instale e inicie Docker com suporte a contêineres Linux e Compose v2.
No Windows, use Docker Desktop com o mecanismo WSL 2.
Execute os comandos abaixo na pasta que contém `main.py`:

```sh
docker compose -f DOCKER/docker-compose.yml config --quiet
docker compose -f DOCKER/docker-compose.yml up -d --build
docker compose -f DOCKER/docker-compose.yml ps
```

- Interface: http://localhost:8080
- Documentação da API: http://localhost:8000/docs
- Verificação da API e conexão ao banco: http://localhost:8000/health

O frontend é compilado na construção da imagem e servido pelo Nginx. O
navegador usa `/api/` no mesmo endereço da interface; o Nginx encaminha as
chamadas para `api:8000`. A API não precisa conter o build do React.
O Nginx resolve novamente o endereço da API quando o contêiner é substituído.

A coleta e o SOM aguardam a API ficar saudável na inicialização. Depois,
ambos repetem as tentativas em seus ciclos se houver falhas de comunicação.
`restart: unless-stopped` permite ao Docker reiniciar processos encerrados
e retomar os serviços após o reinício do Docker, salvo quando parados
explicitamente. Isso não garante que o CLP ou os modelos estejam disponíveis.

## Configuração do CLP

Os padrões são IP `192.168.0.10`, rack `0`, slot `1`, DB `7`, intervalo `1.0`
segundo. Para sobrescrever, defina `PLC_IP`, `PLC_RACK`, `PLC_SLOT`,
`PLC_DB_NUMBER` e `LOOP_SECONDS` no ambiente antes de executar o Compose.
Por exemplo, no PowerShell:

```powershell
$env:PLC_IP = "192.168.0.10"
docker compose -f DOCKER/docker-compose.yml up -d coleta
```

O computador e a rede dos contêineres precisam alcançar o CLP por TCP na
porta 102. Verifique rotas, VPN e firewall se aparecer erro de conexão.
Não é necessário publicar uma porta do coletor para essa conexão de saída.
O coletor tenta reconectar a cada ciclo após falhas. Ele mantém o comportamento
anterior: não armazena medições para reenviar durante indisponibilidade da API.

As portas publicadas podem ser alteradas pelas variáveis `FRONTEND_PORT`
(padrão `8080`) e `API_PORT` (padrão `8000`).

## Modelos e persistência

`ALGORITHMS_AND_DATA/MODEL` é montada somente para leitura no SOM. Disponibilize
os artefatos treinados, compatíveis com o scaler e a versão do scikit-learn
declarada no Dockerfile:

- `som_mahal_full_offline_std_weights.npy`
- `som_mahal_full_offline_std_scaler.pkl`
- `som_mahal_full_offline_std_inv_cov.npy`
- `som_mahal_full_offline_std_ativados.npy`
- `som_mahal_full_offline_std_data_scaled.npy` (necessário para calcular o
  limiar empírico habilitado por padrão; também permite derivar covariância
  e máscara quando ausentes).

Na cópia atual foi encontrado somente o scaler. O SOM aguarda os arquivos
ausentes; não é necessário reconstruir a imagem depois de colocá-los na pasta.
Para trocar modelos já carregados, reinicie `algorithms_and_data`.

O volume `database` guarda o SQLite em `/data/database.db`. Na primeira
execução é criado um banco novo; bancos anteriores não são importados
automaticamente. Se precisar do histórico, faça backup e migre o arquivo
existente com os serviços que gravam no banco parados.

O volume `som_results` guarda `som_frame.png`, `som_status.json` e
`som_anomalies.csv` em `/results`. Para consultar o estado ou copiar o frame:

```sh
docker compose -f DOCKER/docker-compose.yml exec algorithms_and_data cat /results/som_status.json
docker compose -f DOCKER/docker-compose.yml cp algorithms_and_data:/results/som_frame.png ./som_frame.png
```

Esses resultados não são expostos por novos endpoints; a interface e as rotas
existentes foram preservadas. Os volumes sobrevivem à recriação dos contêineres
e a `down`. Não use `down -v` se quiser preservar os dados.

## Gerenciar separadamente

```sh
# Logs (adicione o nome do serviço para filtrar)
docker compose -f DOCKER/docker-compose.yml logs -f

# Parar e retomar somente a coleta
docker compose -f DOCKER/docker-compose.yml stop coleta
docker compose -f DOCKER/docker-compose.yml start coleta

# Reconstruir e atualizar somente os algoritmos
docker compose -f DOCKER/docker-compose.yml up -d --build --no-deps algorithms_and_data

# Recarregar apenas os arquivos do modelo
docker compose -f DOCKER/docker-compose.yml restart algorithms_and_data

# Parar todo o projeto, preservando os volumes
docker compose -f DOCKER/docker-compose.yml down
```

Substitua o nome do serviço nos comandos para gerenciar outro componente.
Cada serviço usa um estágio próprio do mesmo Dockerfile, com dependências
Python específicas declaradas nele; não é necessário instalar o ambiente
Python completo do projeto dentro de cada imagem.
