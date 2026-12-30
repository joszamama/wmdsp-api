# Weighted dominating sets

This project searches for a small set of vertices in a weighted graph. For every vertex outside the set, the weights of its edges to selected vertices must add up to at least a threshold *k*.

The [iterated greedy algorithm](src/main/java/com/upo/wmdsp/components/IG.java) builds an initial solution, removes some vertices and repairs the result. It keeps a new solution when it uses fewer vertices. The same implementation runs locally and through a Spring Boot API.

## Run a small example

Use a JDK with JShell and Maven. The project targets Java 17. This example runs the solver directly on the [included Zachary graph](src/main/resources/graphs/literature/w_zachary.txt).

```sh
git clone https://github.com/joszamama/wmdsp-api.git
cd wmdsp-api
mvn -q compile
jshell --class-path target/classes <<'JAVA'
import com.upo.wmdsp.components.IG;
import com.upo.wmdsp.components.methods.*;
var solver = new IG("literature/w_zachary.txt", 1.0, 10, 0.2,
    InsertionMethod.RANDOM_BASED_INSERTION,
    DestructionMethod.RANDOM_BASED_DESTRUCTION,
    ReconstructionMethod.COMPLETE_BASED_RECONSTRUCTION);
System.out.println(solver.runGreedy());
/exit
JAVA
```

The two returned values are the size of the best set found and the elapsed time in whole seconds. The search is randomized, so results can vary. Here *k* is 1.0, the search stops after 10 consecutive iterations without improvement and the removal fraction is 0.2.

## Explore the implementation

- [Search strategies](src/main/java/com/upo/wmdsp/components/methods) define the available choices for insertion, destruction and reconstruction.
- [Weighted graphs](src/main/resources/graphs/literature) provide more instances for experiments.
- [Gurobi notebook](gurobi/WMDSP.ipynb) contains the optimization model.

## Local API

From the repository root, run `mvn spring-boot:run -Dspring-boot.run.arguments=--server.address=127.0.0.1`. The [controller](src/main/java/com/upo/wmdsp/controllers/IGController.java) accepts a multipart POST to `/api/v1/wmdsp/greedy/compute` with a graph file, the threshold, search limits and strategy names.

[License](LICENSE) · [Issues](https://github.com/joszamama/wmdsp-api/issues)
