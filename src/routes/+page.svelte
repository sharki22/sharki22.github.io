<svelte:head>
  <title>sharki22.github.io</title>
</svelte:head>

<h1>Welcome in</h1>

<button id="Counter" onclick={inc}>count is {count}</button>






<script>
let count=$state(0);

function inc() {
    
    count+=1;
}


</script>
