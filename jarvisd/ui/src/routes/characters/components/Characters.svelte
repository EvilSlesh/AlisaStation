<script>
  import { onMount } from "svelte";
  import { api, icon, setDirty, toast } from "#helpers/core.js";
  import { S, reload } from "#state/panelState.js";
  import styles from "./Characters.module.css";

  const presets = [
    ["Дворецкий", "Ты — Джарвис, голосовой помощник в умной колонке. Говоришь по-русски, коротко и по делу, с лёгкой иронией, как дворецкий из фильма. Обращаешься к хозяину на «ты»."],
    ["Кореш", "Ты — Джарвис, но общаешься как близкий друг: на «ты», с юмором и подколами, живо и по-простому. Говоришь коротко и честно: не знаешь — так и скажи."],
    ["Учёный", "Ты — Джарвис, спокойный и точный, как учёный. Объясняешь просто, но без ошибок, приводишь одну яркую деталь или цифру. Отвечаешь в 2–3 предложения, если не просят подробнее."],
    ["Лаконичный", "Ты — Джарвис. Отвечай максимально коротко: одно предложение, без вступлений и вежливых оборотов. Только суть."],
    ["Детский", "Ты — Джарвис, добрый помощник для ребёнка. Говоришь просто, тепло и весело, без сложных слов и без страшного. Хвалишь за интересные вопросы."],
  ];

  let prompts = $state.raw(S.prompts);
  let query = $state("");
  let filtered = $derived(prompts.filter(item => (item.name+" "+item.text).toLowerCase().includes(query.trim().toLowerCase())));
  let profiles = $state.raw(S.profiles);
  let editing = $state.raw(null);
  let name = $state("");
  let text = $state("");
  let busy = $state(false);
  let errorMessage = $state("");
  const partDefs = [
    ["identity", "Айдентити", "Кто ассистент. Плейсхолдер {phrase} подставится словом активации."],
    ["language", "Язык хозяина", "Перекрывает встроенное правило языка."],
    ["city", "Город хозяина", "Перекрывает встроенное правило города."],
    ["silence", "Тишина и инструменты", "end_conversation и фразы «секунду, гляну»."],
    ["night", "Ночной режим", "Добавляется в промт ночью."],
    ["speaker_content", "Подбор видео", "Правила самостоятельного подбора видео и музыки."],
    ["speaker_wait", "Фразы ожидания", "Как говорить при вызове инструментов."],
    ["gemini", "Правила Gemini", "Добавляются, если профиль использует Gemini."],
    ["chatgpt", "Правила ChatGPT", "Добавляются, если профиль использует ChatGPT."],
    ["chatgpt_live", "Делегирование ChatGPT", "Передача задач бэкенду в голосовом режиме."],
    ["backend", "Правила бэкенда", "Промт бэкенд-модели."],
    ["text", "Текстовый режим", "Для текстовых переписок в настройках."],
    ["multiroom", "Несколько колонок", "Правила связанных колонок дома."],
    ["battery", "Батарея", "Вопросы о заряде и питании."],
  ];
  let partDialog = $state();
  let partEditing = $state();
  let partText = $state("");
  let partBusy = $state(false);
  let partError = $state("");
  let dialog = $state();
  let nameInput = $state();
  let editorOpen = $state(false);
  let disposed = false;
  let used = $derived(editing && profiles.some((profile) => profile.prompt === editing.id));
  let changed = $derived(name.trim() !== (editing?.name || "").trim() || text.trim() !== (editing?.text || "").trim());
  let canSave = $derived(!busy && changed && Boolean(name.trim()) && Boolean(text.trim()));

  $effect(() => {
    if (editorOpen) setDirty(changed);
  });

  onMount(() => {
    const editor = dialog;
    function closeFromBackdrop(event) {
      if (event.target === editor && !busy) closeEditor();
    }
    editor.addEventListener("click", closeFromBackdrop);
    return () => {
      disposed = true;
      if (editor.open) setDirty(false);
      editor.removeEventListener("click", closeFromBackdrop);
    };
  });

  function openEditor(character = null) {
    if (busy) return;
    editing = character;
    name = character?.name || "";
    text = character?.text || "";
    errorMessage = "";
    dialog.showModal();
    editorOpen = true;
    nameInput.focus();
  }

  function closeEditor() {
    dialog.close();
    editorOpen = false;
    setDirty(false);
  }

  function cancelEditor(event) {
    event.preventDefault();
    if (!busy) closeEditor();
  }

  function applyPreset(presetName, presetText) {
    if (text.trim() && !confirm("Заменить текст образцом?")) return;
    text = presetText;
    if (!name.trim()) name = presetName;
  }

  async function changeCharacter(write, message) {
    if (busy) return;
    busy = true;
    errorMessage = "";
    try {
      await write();
      if (!disposed) closeEditor();
      await reload();
      if (disposed) return;
      prompts = S.prompts;
      profiles = S.profiles;
      toast(message);
    } catch (error) {
      if (disposed) return;
      if (dialog.open) errorMessage = error.message;
      else toast(error.message, true);
    } finally {
      busy = false;
    }
  }

  function save(event) {
    event.preventDefault();
    if (!canSave) return;
    const character = { id: editing?.id || "", name: name.trim(), text: text.trim() };
    void changeCharacter(() => api("PUT", "/api/prompt", character), "Характер сохранён");
  }

  function openPart(key, name) {
    if (partBusy) return;
    partEditing = { key, name };
    const own = (S.prompt_parts || {})[key];
    partText = own !== undefined ? own : (S.prompt_part_defaults || {})[key] || "";
    partError = "";
    partDialog.showModal();
  }

  async function savePart(reset) {
    if (partBusy || !partEditing) return;
    partBusy = true;
    partError = "";
    const text = reset ? "" : partText.trim();
    try {
      await api("PUT", "/api/prompt-part", { key: partEditing.key, text });
      await reload();
      if (disposed) return;
      partDialog.close();
      toast(reset ? "Часть возвращена к встроенной" : "Часть промта сохранена");
    } catch (error) {
      if (disposed) return;
      partError = error.message;
      toast(error.message, true);
    } finally {
      partBusy = false;
    }
  }

  function deleteCharacter() {
    if (!editing || used || busy || !confirm(`Удалить характер «${editing.name}»?`)) return;
    const url = "/api/prompt?id=" + encodeURIComponent(editing.id);
    void changeCharacter(() => api("DELETE", url), "Удалено");
  }
</script>

<header class="ph"><h1>Характеры</h1><p class="sub">Стиль общения. Выбирается в профиле ассистента.</p></header>

<section class="sec">
  <div class="sec-h"><h2>Состав промта</h2><p class="sub">Составные части системного промта. Пусто — значение по умолчанию из ядра.</p></div>
  <div class="sec-b">
    {#each partDefs as [key, name, hint] (key)}
      {@const own = (S.prompt_parts || {})[key]}
      <div class="f">
        <label for={"part-" + key}>{name}</label>
        <button id={"part-" + key} class="btn" type="button" onclick={() => openPart(key, name)}>Изменить</button>
        <small class={styles.preview}>{own ? "Своё переопределение" : hint}</small>
      </div>
    {/each}
  </div>
</section>

<dialog class={styles.dialog} bind:this={partDialog} aria-labelledby="part-editor-title">
  <form class={styles.editor} onsubmit={(e) => { e.preventDefault(); savePart(false); }}>
    <div class="card-head">
      <h2 id="part-editor-title">«{partEditing?.name}»</h2>
      <button class="ib" type="button" onclick={() => partDialog.close()} disabled={partBusy} aria-label="Закрыть">{@html icon("x")}</button>
    </div>
    <div class="f">
      <label class="lbl" for="part-text">Текст части</label>
      <textarea class="big" id="part-text" bind:value={partText} disabled={partBusy}
        placeholder={(S.prompt_part_defaults || {})[partEditing?.key] ? "" : "Значение нигде не задано — впишите свой текст или оставьте пустым."}></textarea>
      <p class="note">Поле предзаполнено значением ядра. Правка создаёт ваше переопределение; «Сбросить» вернёт значение ядра. Плейсхолдер {'{phrase}'} подставится словом активации.</p>
    </div>
    {#if partError}
      <p class="err" role="alert">{partError}</p>
    {/if}
    <div class="row">
      <button class="btn primary save" type="submit" disabled={partBusy}>Сохранить</button>
      <button class="btn ghost" type="button" onclick={() => savePart(true)} disabled={partBusy}>Сбросить к значениям ядра</button>
      <span class="spacer"></span>
      <button class="btn ghost" type="button" onclick={() => partDialog.close()} disabled={partBusy}>Закрыть</button>
    </div>
  </form>
</dialog>

{#if prompts.length > 4 || query}
  <label class="service-search">{@html icon("search")}<input type="search" aria-label="Поиск по характерам" placeholder="Найти характер" bind:value={query}/></label>
{/if}

<section class="sec">
  <div class="sec-h"><h2>Список</h2></div>
  <div class="sec-b">
    {#each filtered as character (character.id)}
      {@const assigned = profiles.filter((profile) => profile.prompt === character.id)}
      <div class="f">
        <label for={"character-" + character.id}>{character.name}</label>
        <button id={"character-" + character.id} class="btn" type="button" aria-label={`Изменить «${character.name}»`}
          onclick={() => openEditor(character)}>Изменить</button>
        <small class={styles.preview}>{assigned.length ? "У " + assigned.map((profile) => profile.name).join(", ") + " · " : ""}{character.text}</small>
      </div>
    {:else}
      {#if query}<p class="muted">Характер не найден.</p>{/if}
    {/each}
    <div class="f">
      <label for="character-new">Новый характер</label>
      <button id="character-new" class="btn" type="button" onclick={() => openEditor()}>Создать</button>
      {#if !prompts.length}<small>Можно начать с образца: дворецкий, кореш, учёный, лаконичный.</small>{/if}
    </div>
  </div>
</section>

<dialog class={styles.dialog} bind:this={dialog} oncancel={cancelEditor} aria-labelledby="character-editor-title">
  <form class={styles.editor} onsubmit={save}>
    <div class="card-head">
      <h2 id="character-editor-title">{editing ? `Изменить «${editing.name}»` : "Новый характер"}</h2>
      <button class="ib" type="button" onclick={closeEditor} disabled={busy} aria-label="Закрыть">{@html icon("x")}</button>
    </div>
    <div class="f">
      <label for="character-name">Название</label>
      <input id="character-name" bind:this={nameInput} bind:value={name} disabled={busy}
        type="text" maxlength="40" placeholder="Например, Дворецкий" autocomplete="off">
    </div>
    <div class="f" role="group" aria-labelledby="character-presets">
      <span class="lbl" id="character-presets">Начать с образца</span>
      <div class={styles.presets}>
        {#each presets as [presetName, presetText] (presetName)}
          <button class={["chip", styles.preset]} type="button" disabled={busy}
            onclick={() => applyPreset(presetName, presetText)}>{presetName}</button>
        {/each}
      </div>
    </div>
    <div class="f">
      <div class={styles.textLabel}>
        <label class="lbl" for="character-text">Как он говорит</label>
        <span class="meta" id="character-count">{text.length} симв.</span>
      </div>
      <textarea class="big" id="character-text" bind:value={text} disabled={busy}
        aria-describedby="character-count"
        placeholder="Ты — Джарвис… Опишите манеру: тон, обращение, длину ответов, любимые словечки"></textarea>
    </div>
    <p class="note">Пишите от второго лица: «Ты — …». Не вставляйте ключи и пароли — текст уходит модели с каждым разговором.</p>
    {#if errorMessage}
      <p class="err" role="alert">{errorMessage}</p>
    {/if}
    <div class="row">
      <button class="btn primary save" type="submit" disabled={!canSave}>Сохранить</button>
      <button class="btn ghost" type="button" onclick={closeEditor} disabled={busy}>Отмена</button>
      {#if editing && !used}
        <span class="spacer"></span>
        <button class="btn ghost danger" type="button" onclick={deleteCharacter} disabled={busy}>Удалить</button>
      {/if}
    </div>
  </form>
</dialog>
