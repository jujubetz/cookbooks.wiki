# OOZOtv - Infra AWS

## EC2

Descrição de instâncias:

### Broadcast/Streaming:

* **Nome**: Broadcaster - PerdizesTV
* **ID**: i-0d9521e10bc9355ad
* **Tipo**: c4.2xlarge
* **Zona**: us-east-1d
* **SO**: Windows Server 2016
* **Descrição**: Broadcast URL da TV perdizes
-----
* **Nome**: Broadcaster Sound - PerdizesTV
* **ID**: i-0cc7db1e308da6286
* **Tipo**: t2.micro
* **Zona**: us-east-1d
* **SO**: Windows Server 2016
* **Descrição**: Faz conexão com Broadcast para manter audio aberto

### Homologação:

* **Nome**: Homolog  Nat1
* **ID**: i-daf63c69
* **Tipo**: t2.micro
* **Zona**: us-east-1a
* **SO**: AMZ Linux
* **Descrição**: Nat usada para acessar rede virtual privada (zona us-east-1a) homologação
-----
* **Nome**: Homolog  Nat2
* **ID**: i-9efc551e
* **Tipo**: t2.micro
* **Zona**: us-east-1c
* **SO**: AMZ Linux
* **Descrição**: Nat usada para acessar rede virtual privada (zona us-east-1c) homologação
-----
* **Nome**: Homolog  Nat3
* **ID**: i-a1105b58
* **Tipo**: t2.micro
* **Zona**: us-east-1e
* **SO**: AMZ Linux
* **Descrição**: Nat usada para acessar rede virtual privada (zona us-east-1e) homologação
-----
* **Nome**: Homolog - prom*o
* **ID**: i-01280f02d7dd46d85
* **Tipo**: t2.small
* **Zona**: us-east-1c
* **SO**: AMZ Linux
* **Descrição**: Instancia que hospeda prnmo da homologação (autoscaling)
-----
* **Nome**: Homolog - URL SHORTNER
* **ID**: i-19a0fa82
* **Tipo**: t2.small
* **Zona**: us-east-1a
* **SO**: AMZ Linux
* **Descrição**: Instancia que roda encurtador de URL homologação. https://go.oozo.live/login
-----
* **Nome**: Homolog OOZOapp - api1
* **ID**: i-403f6c4e
* **Tipo**: t2.small
* **Zona**: us-east-1c
* **SO**: AMZ Linux
* **Descrição**: Instancia que roda aplicação/api homologação (Gerada pelo Opsworks baseada em recipes)
-----
* **Nome**: Homolog OOZOapp - app1
* **ID**: i-0aecf4caff619e10d
* **Tipo**: t2.medium
* **Zona**: us-east-1e
* **SO**: *AMZ Linux
* **Descrição**: Instancia que roda aplicação homologação (Gerada pelo Opsworks)
-----
* **Nome**: Homolog OOZOapp - cron1
* **ID**: i-086f6c8a8eadc91ba
* **Tipo**: t2.small
* **Zona**: us-east-1e
* **SO**: AMZ Linux
* **Descrição**: Istancia que roda serviço de agendamento de tarefas para aplicação homologação (Gerada pelo Opsworks)
-----
* **Nome**: Homolog OOZOapp - supervisor3
* **ID**: i-0e46c414b91900bea
* **Tipo**: t2.small
* **Zona**: us-east-1e
* **SO**: AMZ Linux
* **Descrição**: Instancia que processa serviço de filas para aplicação homologação (Gerada pelo Opsworks)
-----
* **Nome**: Homolog OOZOapp - supervisor4
* **ID**: i-037035c8ac846e6ea
* **Tipo**: t2.small
* **Zona**: us-east-1e
* **SO**: AMZ Linux
* **Descrição**: Instancia que processa serviço de filas para aplicação homologação (Gerada pelo Opsworks)

### Produção:

* **Nome**: OOZOapp - cron1
* **ID**: i-7ec3093b
* **Tipo**: t2.small
* **Zona**: us-east-1d
* **SO**: AMZ Linux
* **Descrição**: Instancia que roda serviço de agendamento produção (Gerada pelo opsworks)
-----
* **Nome**: Prod - promo (autoscaling)
* **ID**: i-8d71781e
* **Tipo**: t2.small
* **Zona**: us-east-1a
* **SO**: AMZ Linux
* **Descrição**: Instancia que hospeda promo OOZO.tv produção (autoscaling)
-----
* **Nome**: Prod API - api-app1
* **ID**: i-7f19bbec
* **Tipo**: t2.small
* **Zona**: us-east-1a
* **SO**: AMZ Linux
* **Descrição**: Instancia que roda aplicação/api produção (Gerada pelo Opsworks)
----- 
* **Nome**: Prod API - api-app2
* **ID**: i-8ec04c98
* **Tipo**: t2.small
* **Zona**: us-east-1d
* **SO**: AMZ Linux
* **Descrição**: Instancia que roda aplicação/api produção (Gerada pelo Opsworks)
----- 
* **Nome**: Prod OOZOapp - app1
* **ID**: i-068be0e83f36c1e8f
* **Tipo**: t2.large
* **Zona**: us-east-1c
* **SO**: AMZ Linux
* **Descrição**: Instancia que roda aplicação produção (Gerada pelo Opsworks)
-----
* **Nome**: Prod OOZOapp - app2
* **ID**: i-05b353377a2838f95
* **Tipo**: t2.large
* **Zona**: us-east-1d
* **SO**: AMZ Linux
* **Descrição**: Instancia que roda aplicação produção (Gerada pelo Opsworks)
-----
* **Nome**: Prod OOZOapp - app3
* **ID**: i-0066be6c6efdf8fef
* **Tipo**: t2.large
* **Zona**: us-east-1d
* **SO**: AMZ Linux
* **Descrição**: Instancia que roda aplicação produção (Gerada pelo Opsworks)
-----
* **Nome**: Prod OOZOapp - sup1
* **ID**: i-0b0043f7cbb69c176
* **Tipo**: c4.large
* **Zona**: us-east-1d
* **SO**: AMZ Linux
* **Descrição**: Instancia que processa serviço de filas para aplicação produção (Gerada pelo Opsworks)
-----
* **Nome**: Prod OOZOapp - sup3
* **ID**: i-c7b8dac9
* **Tipo**: c4.large
* **Zona**: us-east-1c
* **SO**: AMZ Linux
* **Descrição**: Instancia que processa serviço de filas para aplicação produção (Gerada pelo Opsworks)
-----
* **Nome**: Prod OOZOapp - sup4
* **ID**: i-00654e6967d0974d3
* **Tipo**: c4.large
* **Zona**: us-east-1a
* **SO**: AMZ Linux:
* **Descrição**: Instancia que processa serviço de filas para aplicação produção (Gerada pelo Opsworks)
-----
* **Nome**: Production - app autoupdater
* **ID**: i-1326898a
* **Tipo**: t2.small
* **Zona**: us-east-1d
* **SO**: AMZ Linux
* **Descrição**: Instancia que roda serviço de update/versionamento para aplicativo player http://download.oozo.tv/home
-----
* **Nome**: Production - Nat1
* **ID**: i-cf77e046
* **Tipo**: m1.small
* **Zona**: us-east-1d
* **SO**: AMZ Linux
* **Descrição**: Nat usada para acessar rede virtual privada (zona us-east-1d) produção
-----
* **Nome**: Production - nat2
* **ID**: i-b64e5d05
* **Tipo**: t2.micro
* **Zona**: us-east-1a
* **SO**: AMZ Linux
* **Descrição**: Nat usada para acessar rede virtual privada (zona us-east-1a) produção
-----
* **Nome**: Production - Nat3
* **ID**: i-daab125a
* **Tipo**: t2.micro
* **Zona**: us-east-1c
* **SO**: AMZ Linux
* **Descrição**: Nat usada para acessar rede virtual privada (zona us-east-1c) produção
-----
* **Nome**: Production - Promo1
* **ID**: i-1fc7e28f
* **Tipo**: t2.medium
* **Zona**: us-east-1a
* **OS**: AMZ Linux
* **Descrição**: Instancia que hospeda promo OOZOtv sem autoscaling (testa de ferro)
-----
* **Nome**: Production - URL SHORTNER
* **ID**: i-6ed337f7
* **Tipo**: t2.small
* **Zona**: us-east-1d
* **SO**: AMZ Linux
* **Descrição**: Instancia que roda encurtador de URL produção. https://go.oozo.tv/login

## Projetos oozo/Alfa: EC2

* **None**: Globo.com - Altas horas app 1
* **ID**: i-aaa34e35
* **Tipo**: t2.medium
* **Zona**: us-east-1c
* **SO**: AMZ Linux
* **Descrição**: Projeto Altas Horas Globo
-----
* **Nome**: Globo.com - Bravecto
* **ID**: i-078754a02acb587e3
* **Tipo**: t2.medium
* **Zona**: us-east-1d
* **SO**: AMZ Linux
* **Descrição**: Projeto Bravecto Globo https://bravecto.oozo.tv
-----
* **None**: Globo.com - Mosaico
* **ID**: i-0f82bce1c6735b385
* **Tipo**: t2.small
* **Zona**: us-east-1d
* **SO**: AMZ Linux
* **Descrição**: Projeto Eotimoedobem Globo https://mosaico.oozo.tv

# OpsWorks

Serviço usado para autoscaling, deploy e monitoramento. Foi dividido em tres stacks: Homolog, Produção e Api. Cada uma com seus respectivos recipes e repositorios.


