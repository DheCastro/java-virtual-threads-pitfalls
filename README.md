# java-virtual-threads-pitfalls (EN-US)

Practical, executable demos of the key concepts and pitfalls of **Project Loom (Java 21)**.

Each class is self-contained, with no external dependencies, and produces explanatory logs that make the concepts visible in real time.

> Supporting repository for the **Java in Real Production** article series, published on [dev.to](https://dev.to) — links at the bottom of this README.

---

## Prerequisites

**Java 21+** — nothing here works without it.

```bash
java -version
# openjdk 21 or higher
```

---

## Demos

### 1. `VirtualThreadsDemo.java` — The Stampede Effect
Demonstrates what happens when Virtual Threads access a limited resource (database) with no concurrency control.

| Scenario | Result |
|---|---|
| Without control | 420 out of 500 requests rejected (84% failure rate) |
| With `Semaphore` | 500 out of 500 requests processed, zero rejections |

```bash
java src/VirtualThreadsDemo.java
```

---

### 2. `ThreadBenchmark.java` — Platform vs Virtual Threads
Comparative benchmark between Platform Threads and Virtual Threads across two distinct workload profiles, with a full report on time, throughput, and memory.

| Scenario | What it measures |
|---|---|
| Pure I/O | Where Virtual Threads shine — gains can exceed 20x |
| I/O + CPU | The honest counterpoint — gains exist, but are smaller |

```bash
java src/ThreadBenchmark.java
```

To adjust the load volume, edit the constants at the top of the class:

```java
private static final int[] WORKLOADS           = { 100, 500, 1_000, 5_000, 10_000 };
private static final int   IO_LATENCY_MS       = 100;
private static final int   CPU_WORK_ITERATIONS = 50_000;
```

---

### 3. `ThreadPinningDemo.java` — Thread Pinning
Demonstrates the `synchronized` + I/O problem (Thread Pinning) and the fix with `ReentrantLock`. Log timestamps make the behavior visible to the naked eye.

| Scenario | Time (20 threads × 300ms of I/O) |
|---|---|
| `synchronized` + I/O | ~6,000ms — threads execute serially |
| `ReentrantLock` + I/O outside the lock | ~300ms — threads execute in parallel |

```bash
java src/ThreadPinningDemo.java
```

To see pinning reported by the JVM itself:

```bash
java -Djdk.tracePinnedThreads=full src/ThreadPinningDemo.java
```

---

## Concepts Covered

- Difference between **Platform Threads**, **Virtual Threads**, and **Carrier Threads**
- **Thread Pinning** — when and why `synchronized` blocks Carrier Threads
- **Stampede Effect** — how Virtual Threads can bring down a database without concurrency control
- `Semaphore` as an access control mechanism for scarce resources
- Throughput and memory comparison between both thread models

---

## Related Articles

- [Part 1 — Virtual Threads in Java 21: The End of the Scarcity Era (and the Pitfalls That Can Take You Down)](#)
- [Part 2 — Virtual Threads in Real Production: Docker, Kubernetes, and What the Dashboards Don't Tell You](#)

---

## References

- [JEP 444 — Virtual Threads (Java 21)](https://openjdk.org/jeps/444)
- [JEP 491 — Synchronize Virtual Threads without Pinning (Java 24)](https://openjdk.org/jeps/491)
- [Spring Boot 3.2 Release Notes — Virtual Threads](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.2-Release-Notes)

# java-virtual-threads-pitfalls (PT-BR)

Demonstrações práticas e executáveis dos principais conceitos e armadilhas do **Project Loom (Java 21)**.

Cada classe é autocontida, sem dependências externas, e produz logs explicativos que tornam os conceitos visíveis em tempo real.

> Repositório de apoio à série de artigos **Java em Produção de Verdade**, publicada no [dev.to](https://dev.to) — links ao final deste README.

---

## Pré-requisito

**Java 21+** — sem isso nada aqui funciona.

```bash
java -version
# openjdk 21 ou superior
```

---

## Demos

### 1. `VirtualThreadsDemo.java` — O Efeito Manada
Demonstra o que acontece quando Virtual Threads acessam um recurso limitado (banco de dados) sem nenhum controle de concorrência.

| Cenário | Resultado |
|---|---|
| Sem controle | 420 de 500 requisições rejeitadas (84% de falha) |
| Com `Semaphore` | 500 de 500 requisições processadas, zero rejeições |

```bash
java src/VirtualThreadsDemo.java
```

---

### 2. `ThreadBenchmark.java` — Platform vs Virtual Threads
Benchmark comparativo entre Platform Threads e Virtual Threads em dois perfis de carga distintos, com relatório completo de tempo, throughput e memória.

| Cenário | O que mede |
|---|---|
| I/O puro | Onde Virtual Threads brilham — ganho pode passar de 20x |
| I/O + CPU | O contraponto honesto — ganho existe, mas é menor |

```bash
java src/ThreadBenchmark.java
```

Para ajustar o volume de carga, edite as constantes no topo da classe:

```java
private static final int[] WORKLOADS       = { 100, 500, 1_000, 5_000, 10_000 };
private static final int   IO_LATENCY_MS   = 100;
private static final int   CPU_WORK_ITERATIONS = 50_000;
```

---

### 3. `ThreadPinningDemo.java` — Thread Pinning
Demonstra o problema do `synchronized` com I/O (Thread Pinning) e a solução com `ReentrantLock`. Os timestamps nos logs tornam o comportamento visível a olho nu.

| Cenário | Tempo (20 threads × 300ms de I/O) |
|---|---|
| `synchronized` + I/O | ~6.000ms — threads executam em série |
| `ReentrantLock` + I/O fora do lock | ~300ms — threads executam em paralelo |

```bash
java src/ThreadPinningDemo.java
```

Para ver o pinning sendo reportado pela própria JVM:

```bash
java -Djdk.tracePinnedThreads=full src/ThreadPinningDemo.java
```

---

## Conceitos cobertos

- Diferença entre **Platform Threads**, **Virtual Threads** e **Carrier Threads**
- **Thread Pinning** — quando e por que o `synchronized` trava as Carrier Threads
- **Efeito Manada** — como Virtual Threads podem derrubar o banco de dados sem controle
- `Semaphore` como mecanismo de controle de acesso a recursos escassos
- Comparativo de throughput e memória entre os dois modelos de threads

---

## Artigos relacionados

- [Parte 1 — Virtual Threads no Java 21: O Fim da Era da Escassez (e as Armadilhas que Podem Lhe Derrubar)](https://dev.to/dhellano_castro_c5aba0c56/virtual-threads-no-java-21-o-fim-da-era-da-escassez-e-as-armadilhas-que-podem-lhe-derrubar-1m4k)
- [Parte 2 — Virtual Threads em Produção de Verdade: Docker, Kubernetes e o que os Dashboards não te Contam](https://dev.to/dhellano_castro_c5aba0c56/virtual-threads-em-producao-de-verdade-docker-kubernetes-e-o-que-os-dashboards-nao-te-contam-3na6)

---

## Referências

- [JEP 444 — Virtual Threads (Java 21)](https://openjdk.org/jeps/444)
- [JEP 491 — Synchronize Virtual Threads without Pinning (Java 24)](https://openjdk.org/jeps/491)
- [Spring Boot 3.2 Release Notes — Virtual Threads](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.2-Release-Notes)