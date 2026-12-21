# UALSpeed

**A distributed system for Formula 1 race data.** UALSpeed imports real races, results and telemetry from [FastF1](https://github.com/theOehrly/Fast-F1) and [OpenF1](https://openf1.org), stores them across replicated PostgreSQL databases, and serves them to a live race dashboard. A metrics service watches every part of the system and shows what breaks and how fast it recovers.

It was built as a team project at Universidade Autónoma de Lisboa (UAL).

## What it does

- **Live race view.** Pick a race and follow the classification, the gap to the leader and each driver's telemetry: top speed, RPM, throttle, braking, DRS time, tyre strategy and pit stops.
- **Real data import.** Choose a season, pick a Grand Prix from the official calendar and import it. Results, laps, weather and telemetry are fetched and stored for you.
- **Admin.** Register teams and drivers and manage the races in the database.
- **Metrics.** Health, latency and throughput of every service, refreshed every few seconds.
- **Failure demo.** Take the data service down for 20 seconds, or fire a burst of 1,000 events, and watch the metrics react.

## Architecture

Each service has its own job and its own database. They only talk to each other over HTTP.

| Service | Stack | Port | Role |
| --- | --- | --- | --- |
| Frontend | HTML, CSS, JS on nginx | 8080 | Live race, admin and metrics dashboard |
| Results service | Flask | 5002 | Teams, drivers, races, classifications, standings, weather, calendar and FastF1 import |
| Data service | Flask | 5003 | Car telemetry, performance per driver, tyre stints and race simulation |
| Metrics service | Flask | 5004 | Health checks, latency history, event throughput |
| Cluster manager | FastAPI + Redis | 8000 | Registers worker nodes, takes heartbeats, routes FastF1 work |
| Workers 1 and 2 | FastAPI | 8001, 8002 | Fetch and cache FastF1 sessions, laps and telemetry |
| PostgreSQL | Postgres 15 | 5433 to 5451 | A primary and a replica each for results and data, plus one for metrics |

Writes go to the primary database and reads go to the replica. If the replica is unreachable, reads fall back to the primary. In Docker Swarm (`docker-stack.yml`), the frontend and each Flask service run as two replicas behind the swarm's load balancer.

## Run it

You need Docker with Compose.

```bash
git clone https://github.com/Herpinho/UALSpeed-a-Formula-1-Management-system.git
cd UALSpeed-a-Formula-1-Management-system
docker compose up --build
```

Then open http://localhost:8080. On the **Métricas** page, press **Abrir corrida demo** to load a ready-made race. To pull a real Grand Prix, press **+ Adicionar corrida** on the **Administração** page. A first FastF1 import takes a minute or two while the session downloads; later ones come from the cache.

To run it as a swarm instead:

```bash
docker swarm init
docker build -t ualspeed-frontend:latest ./frontend
docker build -t ualspeed-results:latest ./results_service
docker build -t ualspeed-data:latest ./data_service
docker build -t ualspeed-metrics:latest ./metrics_service
docker stack deploy -c docker-stack.yml ualspeed
```

## Repository layout

| Path | What |
| --- | --- |
| `frontend/` | The dashboard, a single `index.html` |
| `results_service/` | Results API: `controller.py` (routes), `model.py`, `schema.sql` |
| `data_service/` | Telemetry API, same layout |
| `metrics_service/` | Metrics API, same layout |
| `clusters/cluster-ualspeed/` | Cluster manager and the two FastF1 workers |
| `docker-compose.yml` | Everything on one machine |
| `docker-stack.yml` | The same system on Docker Swarm, with replicas |

## Team

Built by [Herpinho](https://github.com/Herpinho), [TioRafa98](https://github.com/TioRafa98), [AfonsoManzoni](https://github.com/AfonsoManzoni) and [Correia05](https://github.com/Correia05).

Released under the [MIT License](LICENSE). Formula 1 data comes from FastF1 and OpenF1. This project is not affiliated with Formula 1.
