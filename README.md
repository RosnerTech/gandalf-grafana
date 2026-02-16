# 🚀 Grafana com Docker via Portainer

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Portainer](https://img.shields.io/badge/Portainer-13BEF9?style=for-the-badge&logo=portainer&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![VS
Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)

------------------------------------------------------------------------

## 🛠 Tecnologias Utilizadas

-   🐳 Docker
-   🧱 Portainer (Stacks)
-   🐧 Linux
-   💻 Visual Studio Code
-   📊 Grafana

------------------------------------------------------------------------

## 📦 Sobre o Projeto

Este repositório demonstra como instalar o **Grafana utilizando Docker
via Portainer**, utilizando Stack (Docker Compose), variáveis `.env` e
persistência de dados organizada em `/opt/docker`.

O objetivo é manter um ambiente limpo, organizado e próximo de produção.

------------------------------------------------------------------------

## 📂 Persistência de Dados

Os dados do Grafana são persistidos em:

    /opt/docker/grafana

Antes de subir a stack:

``` bash
sudo mkdir -p /opt/docker/grafana
sudo chown -R 472:472 /opt/docker/grafana
```

> O Grafana roda com o usuário interno `472`.\
> Sem essa permissão, ocorrerá erro de acesso.

------------------------------------------------------------------------

## 🌐 Contato

**Autor:** RosnerTech\
📧 Email: rosner@rosnertech.com.br\
📝 Blog: https://blog.rosnertech.com.br\
🎥 YouTube: https://www.youtube.com/@rosnertech

------------------------------------------------------------------------

© 2026 RosnerTech -- Infraestrutura & Automação
