# Análise de Metodologia: 12-Factor App

Abaixo são identificado os pontos em que a aplicação já atente ou não a metodologia dos 12-Factor App descrito em https://12factor.net/pt_br/ para um ambiente de produção mais robusto:

## Os Doze Fatores

### I. Base de Código
- Uma base de código com rastreamento utilizando controle de revisão, muitos deploys

**R:** Atende os requisitos, pois o mesmo está utilizando o github para controle de versão.
https://github.com/dougls/toggle-master-monolith

### II. Dependências
- Declare e isole as dependências

**R:** Atende os requisitos, pois existe arquivo de manifesto 
Arquivo requirements.txt

### III. Configurações
- Armazene as configurações no ambiente

**R:** Atende os requisitos, pois são utilizado variáveis de ambiente para conectar ao bando de dados.
```bash
export DB_HOST='<aqui-vai-o-endpoint-do-seu-rds>'
export DB_NAME='<nome-do-banco-de-dados-que-voce-criou>'
export DB_USER='<usuario-admin-do-rds>'
export DB_PASSWORD='<senha-do-usuario-admin>'
```

### IV. Serviços de Apoio
- Trate os serviços de apoio, como recursos ligados

**R:** Atende os requisitos, pois o endereço do banco de dados é uma variável de ambiente que pode ser trocada facilmente.
```bash
export DB_HOST='<aqui-vai-o-endpoint-do-seu-rds>'
```

### V. Construa, lance, execute
- Separe estritamente os builds e execute em estágios

**R:** Não atende, pois não existe ciclo de vida. O processo é feito manualmente. 

### VI. Processos
- Execute a aplicação como um ou mais processos que não armazenam estado

**R:** Atende os requisitos, pois o processo está separado dos dados, que ficam armazenados no banco de dados.

### VII. Vínculo de porta
- Exporte serviços por ligação de porta

**R:** Atende os requisitos, pois a aplicação não depende de uma aplicação externa, como o nginx ou apache para funcionar.
```python
if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

### VIII. Concorrência
- Dimensione por um modelo de processo

**R:** Atende os requisitos, é possível subir várias cópias da aplicação para escalar horizontalmente, porém a infraestrutura implementada na AWS para esse Tech Challenge não tem um load balance na frente para permitir essa abordagem.

### IX. Descartabilidade
- Maximizar a robustez com inicialização e desligamento rápido

**R:** Atende os requisitos, pois é possível descartar a instância da aplicação e subir outra, já que os dados ficam armazenados no banco de dados.

### X. Dev/prod semelhantes
- Mantenha o desenvolvimento, teste, produção o mais semelhante possível

**R:** Atende os requisitos, apesar de neste momento só existe um ambiente, seria possível subir outros ambientes com respectivas variáveis de ambiente.

### XI. Logs 
- Trate logs como fluxo de eventos

**R:** Atende os requisitos, a saída de log da aplicação (gunicorn) está na saída padrão do linux (stdout)
```bash
(venv) [ec2-user@ip-172-31-0-218 toggle-master-monolith]$ gunicorn --bind 0.0.0.0:5000 app:app
[2026-05-04 22:25:18 +0000] [26783] [INFO] Starting gunicorn 20.1.0
[2026-05-04 22:25:18 +0000] [26783] [INFO] Listening at: http://0.0.0.0:5000 (26783)
[2026-05-04 22:25:18 +0000] [26783] [INFO] Using worker: sync
[2026-05-04 22:25:18 +0000] [26784] [INFO] Booting worker with pid: 26784
[2026-05-04 22:26:10 +0000] [26783] [INFO] Handling signal: winch
```

### XII. Processos de Admin
- Executar tarefas de administração/gerenciamento como processos pontuais

**R:** Atende os requisitos, por exemplo o processo de inicialização do banco de dados está sendo realizado por um processo separado.
```python
def init_db()
```
