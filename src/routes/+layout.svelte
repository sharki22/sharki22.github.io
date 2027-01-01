<script>
  import '../app.css';
import { resolve,asset} from '$app/paths';
  let { children } = $props();
</script>

<header>

  <nav id="header">
		<a href={resolve('/')}>Главная</a>
		<a href={resolve("/about")}>О проекте</a>
  </nav>

</header>

<main>

  {@render children()}

</main>