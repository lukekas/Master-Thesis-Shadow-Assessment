<script>
  import { Container, Row, Col, Spinner } from "@sveltestrap/sveltestrap";
  import { onMount } from "svelte";

  const url = "http://localhost:8080";
  let isLoading = $state(true);
  let results = $state({});

  let overallPerformance = $derived(results.performance || 0);
  let bar = $derived.by(() => {
    if (!results.value_counts) return {};
    const totalVotes = Object.values(results.value_counts).reduce(
      (a, b) => a + b,
      0,
    );
    const percentages = {};
    for (const [category, count] of Object.entries(results.value_counts)) {
      let color;
      switch (category) {
        case "0.0":
          color = "red";
          break;
        case "0.5":
          color = "grey";
          break;
        case "1.0":
          color = "green";
          break;
        default:
          color = "lightgray";
      }
      percentages[color] = (count / totalVotes) * 100;
    }
    return percentages;
  });

  const getResults = async () => {
    await fetch(`${url}/evaluation_results`)
      .then((res) => res.json())
      .then((data) => {
        results = data;
      });
  };

  onMount(() => {
    getResults();
  });
</script>

<svelte:head>
  <title>Shadow Assessment</title>
</svelte:head>

<div
  style="position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(255, 255, 255, 0.8); background-size: cover;"
  hidden={!isLoading}
>
  <div
    class="text-center my-4"
    style="position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%);"
  >
    <Spinner color="primary" />
  </div>
</div>

<h1 class="text-center my-4">Results</h1>
<Container class="mx-auto">
  <Row style="height: 80vh;">
    <Col>
      <div class="text-center" style="height: 100%;">
        <div
          class="embed-responsive embed-responsive-1by1"
          style="height: 100%;"
        >
          <iframe
            class="embed-responsive-item"
            src={`${url}/evaluation_results_map`}
            title="Calculated shadows"
            style="width: 100%; height: 100%;"
            onload={() => (isLoading = false)}
          ></iframe>
        </div>
      </div>
    </Col>
  </Row>
  <br />
  <Row>
    <div
      style="display: flex; margin: 0; padding: 0; min-width: 100%; width: 100%; height: 20px; background: lightgray;"
    >
      {#each Object.entries(bar) as [color, percentage]}
        <div
          class="bar-segment"
          style={`display: block; margin: 0; padding: 0; width: ${percentage}%; background: ${color};`}
        >
          <div class="tooltip">
            {color}: {percentage.toFixed(2)}% ({results.value_counts
              ? results.value_counts[
                  color === "red"
                    ? "0.0"
                    : color === "grey"
                      ? "0.5"
                      : color === "green"
                        ? "1.0"
                        : "unknown"
                ] || 0
              : 0} votes)
          </div>
        </div>
      {/each}
    </div>
  </Row>
  <Row>
    Overall Performance: {(overallPerformance * 100).toFixed(2)}%
  </Row>
  <Row class="text-center my-4">
    <a href="/">Back to main page</a>
  </Row>
</Container>

<style>
  .tooltip {
    position: absolute;
    bottom: calc(100% + 8px);
    left: 50%;
    transform: translateX(-50%);
    background-color: rgba(0, 0, 0, 0.7);
    color: #fff;
    padding: 5px;
    border-radius: 3px;
    font-size: 12px;
    white-space: nowrap;
    opacity: 0;
    transition: opacity 0.3s ease;
    pointer-events: none;
  }

  .tooltip::after {
    content: "";
    position: absolute;
    top: 100%;
    left: 50%;
    transform: translateX(-50%);
    border-width: 5px;
    border-style: solid;
    border-color: rgba(0, 0, 0, 0.7) transparent transparent transparent;
  }

  .bar-segment {
    position: relative;
  }

  .bar-segment:hover .tooltip {
    opacity: 1;
  }
</style>
