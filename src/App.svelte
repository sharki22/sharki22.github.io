<h1>Welcome in</h1>

<button id="Counter" onclick={inc}>count is {count}</button>

<button id="Counter" onclick={doublee}>count is {count}</button>
<script>
let count=$state(0);

function inc() {
    
    count+=1;
}


function doublee() {
  count*=2;
}
</script>

