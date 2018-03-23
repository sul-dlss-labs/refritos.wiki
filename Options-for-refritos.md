**Goals**: Run processes that happen when an object is deposited or updated. Ideally we want to define the DAG in one place, so that configuration and reasoning about the system is easy.

**Challenge**: How do we keep track of the state, given that upon exiting one step, it could route to one of many exit edges on the DAG.  


**Question**: Does a worker know how to do all the tasks or just one specific task.  If all the tasks, it may be harder to develop because of lots of dependencies. It might be easier to deploy, because there is only one codebase to manage.

1. Kinesis jobs, chained. Each job would publish a message to a Kinesis stream upon exiting.  Subsequent jobs subscribe to those emitted messages.
    * Advantages:
      * Simple. We don't have to build anything
      * Changes to a task only affect the workers who run the task.
    * Disadvantages:
      * Special configuration needed to deliver the message to more than one consumer.
      * No centrally managed DAG.
      * Each worker can only handle a single task(right?) This means we're running a lot of containers even if they aren't utilized.
      * Hard to reason about where a job is in the process.
      * Many codebases to reason about/manage
      * We need to manage splitting/merging shards to avoid the resource limits.
      * We need to workaround the 24h message expiry period.
      * Relatively heavy containers to support JVM and KCL.

1. A central controller/router app - using SQS.
    * Advantage:
      * Not terribly difficult. We know how to build this. It is similar to SDR2 infrastructure.
      * Could have a centrally managed DAG.
      * Each worker can run any of the tasks (ActiveJob model). We can scale the number of workers as needed to improve throughput.
      * Changes to a single task requires redeploying all tasks.
    * Disadvantage
      * Another code base to maintain.
      * We have to use/setup/monitor many queues
      * Homebuild router likely means we will introduce bugs (vs using an existing system)
  
1. AWS Batch
    * Advantage:
      * Built into AWS.
      * Can take advantage of market pricing for CPUs.
    * Disadvantage:
      * Doesn't seem to have a routing facility. Could use step-functions to overcome this.
      * Vendor lock in. It looks like doing complex things -> Step Functions -> Lambda.
    * Examples:
      * [AWS Batch Genomics](https://github.com/aws-samples/aws-batch-genomics)

1. Storm/Heron (https://twitter.github.io/heron/)
    * Advantage:
      * Built for this use case.
      * Centrally managed DAG.
      * Automatically passes jobs out to workers.
      * Build for big data. Well tested.
      * Built in metrics
    * Disadvantage:
      * Limited to JVM or Python for jobs
      * Not part of AWS. Would require deployment on EC2 -- more maintenance intensive.
      * Hard to scale with regard to prices(?)
      * Changes to a single task would require deploying all tasks.
      * We don't have familiarity with this system.
