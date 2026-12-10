<script lang="ts">
  import Parser from "$lib/utils/CMS/parser.svelte";
  import homeDoc from "$lib/assets/cms/home.json";
  import type { CmsDocumentObject } from "$lib/utils/CMS";
  import { metadata } from "$lib/app/stores";
  import { onMount } from "svelte";

  const doc: CmsDocumentObject = homeDoc as CmsDocumentObject;

  onMount(() => {
    metadata.set({
      title: "Kooper's Portfolio",
      description:
        "I'm Kooper, a front-end developer. Explore my projects and get in touch.",
    });
  });
</script>

<div class="box-border p-0 sm:p-8 w-full h-full">
  <div class="w-full max-w-full h-full max-h-full bg-white overflow-y-scroll p-4">
    <Parser {doc} />
  </div>
</div>
