<script>
  import {
    Container,
    Row,
    Col,
    Button,
    ButtonGroup,
    Spinner,
    Dropdown,
    DropdownToggle,
    DropdownMenu,
    DropdownItem,
  } from "@sveltestrap/sveltestrap";
  import { onMount } from "svelte";

  const url = "http://localhost:8080";
  let imageName = $state("");
  let imagePath = $state("");
  let shadowPath = $state("");
  let nextImageName = $state("");
  let isLoading = $state(false);
  let allImages = $state([]);

  const fetchImage = async (image) => {
    isLoading = true;
    const requestUrl = `${url}/current_image${image ? `?image_name=${image}` : ""}`;
    const currentImage = await fetch(requestUrl).then((res) => res.json());
    imageName = currentImage.image_name;
    imagePath = url + currentImage.file_path;
    shadowPath = url + currentImage.shadow_path;
    nextImageName = currentImage.next_file_path;
  };

  const fetchAllImages = async () => {
    await fetch(`${url}/images`)
      .then((res) => res.json())
      .then((res) => {
        allImages = res["images"];
      });
  };

  onMount(async () => {
    fetchImage();
    fetchAllImages();
  });

  const handleVote = async (vote) => {
    await fetch(`${url}/submit_evaluation/${imageName}?evaluation=${vote}`, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
      },
    }).then(() => {
      fetchImage(nextImageName);
      fetchAllImages();
    });
  };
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

<h1 class="text-center my-4">Assess the shadows</h1>
<Container class="mx-auto">
  <Row>
    <div class="image-picker-scroll mx-auto">
      <ButtonGroup>
        {#each allImages as img}
          <Button
            color={img["shadow_analysis_result"] === 0
              ? "danger"
              : img["shadow_analysis_result"] === 1
                ? "success"
                : img["shadow_analysis_result"] === null
                  ? "light"
                  : "secondary"}
            on:click={() => fetchImage(img["image_name"])}
            >{img["image_name"]}</Button
          >
        {/each}
      </ButtonGroup>
    </div>
  </Row>
  <Row>
    <Col class="text-center">
      <h5>Reference Image ({imageName})</h5>
    </Col>
    <Col class="text-center">
      <h5>Calculated Shadows</h5>
    </Col>
  </Row>
</Container>
<Container class="mx-auto">
  <Row>
    <Col>
      <div class="text-center">
        <img src={imagePath} alt="Reference" class="img-fluid" />
      </div>
    </Col>
    <Col>
      <div class="text-center" style="height: 100%;">
        <div
          class="embed-responsive embed-responsive-1by1"
          style="height: 100%;"
        >
          <iframe
            class="embed-responsive-item"
            src={shadowPath}
            title="Calculated shadows"
            style="width: 100%; height: 100%;"
            onload={() => (isLoading = false)}
          ></iframe>
        </div>
      </div>
    </Col>
  </Row>
</Container>

<br />

<Container class="mx-auto">
  <Row class="mx-5">
    <Col>
      <div class="text-center">
        <Button color="success" class="mb-3" on:click={() => handleVote(1.0)}
          >Fits perfectly</Button
        >
      </div>
    </Col>
    <Col>
      <div class="text-center">
        <Button color="secondary" class="mb-3" on:click={() => handleVote(0.5)}
          >Fits somewhat</Button
        >
      </div>
    </Col>
    <Col>
      <div class="text-center">
        <Button color="danger" class="mb-3" on:click={() => handleVote(0.0)}
          >Does not fit</Button
        >
      </div>
    </Col>
  </Row>
  <Row>
    <a href="/result" class="text-center mx-auto">Go to results</a>
  </Row>
</Container>

<style>
  .image-picker-scroll {
    width: 100%;
    overflow-x: auto;
    overflow-y: hidden;
    -webkit-overflow-scrolling: touch;
  }

  .image-picker-scroll :global(.btn-group) {
    display: inline-flex;
    flex-wrap: nowrap;
  }

  .image-picker-scroll :global(.btn) {
    white-space: nowrap;
  }
</style>
