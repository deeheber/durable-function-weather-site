# Durable Function Weather Site

Is it raining in Pittsburgh? This site checks the weather on a schedule and answers YES or NO.

![The deployed site](docs/site.png)

I'd already built this as a Step Function in [weather-site](https://github.com/deeheber/weather-site). When [Lambda durable functions](https://docs.aws.amazon.com/lambda/latest/dg/durable-functions.html) came out at re:Invent 2025, I rebuilt it to see how the two compare. What I found is in [this blog post](https://danielleheberling.xyz/blog/durable-functions/).

## How it works

![Workflow diagram](docs/workflow.svg)

Lambda saves each step's result, so a retry picks up where the last run stopped. The whole workflow is in [weather-workflow.ts](src/functions/weather-workflow.ts).

Saved results are readable in the execution history. That's why the weather step fetches the API key itself instead of getting it from an earlier step.

## Step Functions vs. durable functions

|                     | Step Functions                         | Durable functions               |
| ------------------- | -------------------------------------- | ------------------------------- |
| Workflow definition | JSON/YAML state machine (ASL)          | TypeScript                      |
| State               | Managed by the service                 | Checkpointed by the SDK         |
| AWS calls           | `CallAwsService` task                  | AWS SDK inside `ctx.step()`     |
| HTTP calls          | `HttpInvoke` task and a Connection     | `fetch()` inside `ctx.step()`   |
| Branching           | `Choice` state with JSONata            | `if`                            |
| Parallel work       | `Parallel` state                       | `ctx.parallel()`                |
| Generating the page | Separate Lambda                        | Another step                    |
| Schedule            | EventBridge Scheduler to Step Function | EventBridge Scheduler to Lambda |
| What gets deployed  | State machine, Connection and Lambda   | One Lambda                      |

## Run it yourself

You'll need an AWS account and an [OpenWeatherMap](https://openweathermap.org/api/one-call-3) API key. [DEPLOYMENT.md](DEPLOYMENT.md) has the steps.

The Lambda stays on Node.js 24 because that's the newest version [durable functions support](https://docs.aws.amazon.com/lambda/latest/dg/durable-supported-runtimes.html).
