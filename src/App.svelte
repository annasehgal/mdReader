<script>
  import { unified } from 'unified';
  import remarkParse from 'remark-parse';
  import remarkGfm from 'remark-gfm';
  import remarkRehype from 'remark-rehype';
  import rehypeSanitize from 'rehype-sanitize';
  import rehypeStringify from 'rehype-stringify';
  import sample from '../public/samples/welcome.md?raw';

  const markdown = unified().use(remarkParse).use(remarkGfm)
    .use(remarkRehype).use(rehypeSanitize).use(rehypeStringify);
  let name = $state('welcome.md');
  let text = $state(sample);
  let error = $state('');
  let latestRead = 0;
  let html = $derived(String(markdown.processSync(text)));

  async function openFile(event) {
    const input = event.currentTarget;
    const file = input.files?.[0];
    input.value = '';
    if (!file) return;
    const readId = ++latestRead;
    try {
      const content = await file.text();
      if (readId !== latestRead) return;
      name = file.name;
      text = content;
      error = '';
    } catch {
      if (readId === latestRead) error = 'Could not read that file. Please try again.';
    }
  }
</script>

<main>
  <header class="topbar">
    <div class="brand"><span class="brand-mark" aria-hidden="true">m.</span><span>mdReader</span></div>
    <span class="topbar-note">Your reading space</span>
  </header>
  <div class="workspace">
    <div class="workspace-heading">
      <div><h1>Make space to read.</h1><p>Open a Markdown file and settle in.</p></div>
      <label class="open"><span aria-hidden="true">＋</span> Open file<input type="file" accept=".md,.markdown,text/markdown,text/plain" onchange={openFile} /></label>
    </div>
    <section class="document" aria-label="Document">
      <div class="document-bar"><span class="document-icon" aria-hidden="true">▤</span><span class="filename">{name}</span><span class="document-type">Markdown</span></div>
      {#if error}<p class="error" role="alert">{error}</p>{/if}
      <article>{@html html}</article>
    </section>
    <p class="workspace-footer">Open a file to replace the sample document.</p>
  </div>
</main>
