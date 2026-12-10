<script lang="ts">
  import Parser from "$lib/utils/CMS/parser.svelte";
  import aboutDoc from "$lib/assets/cms/about.json";
  import type { CmsDocumentObject } from "$lib/utils/CMS";
  import { metadata } from "$lib/app/stores";
  import { onMount } from "svelte";

  const doc: CmsDocumentObject = aboutDoc as CmsDocumentObject;

  onMount(() => {
    metadata.set({
      title: "About Me",
      description:
        "Learn about Kooper Lingohr, a software developer in Melbourne specializing in front-end development.",
    });
  });
</script>

<div class="box-border p-8 w-full h-full">
  <div class="w-full max-w-full h-full max-h-full bg-white overflow-y-scroll p-4">
    <Parser {doc} />
  </div>
</div>
