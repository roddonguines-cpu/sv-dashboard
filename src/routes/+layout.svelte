<script>
	let currentPage = 'dashboard';
	let sidebarOpen = true;

	function goTo(page) {
		currentPage = page;
	}

	function toggleSidebar() {
		sidebarOpen = !sidebarOpen;
	}
</script>

<div class="layout">

	
	<header class="header">
		<button class="toggle-btn" on:click={toggleSidebar}>
			☰
		</button>
		<h2>Inventory Management System</h2>
	</header>

	<div class="body">

		
		<aside class="sidebar" class:collapsed={!sidebarOpen}>
			<ul>
				<li class:active={currentPage === 'dashboard'}
					on:click={() => goTo('dashboard')}>
					<span class="icon">🏠</span>
					{#if sidebarOpen}<span>Dashboard</span>{/if}
				</li>

				<li class:active={currentPage === 'products'}
					on:click={() => goTo('products')}>
					<span class="icon">📦</span>
					{#if sidebarOpen}<span>Products</span>{/if}
				</li>

				<li class:active={currentPage === 'borrowed'}
					on:click={() => goTo('borrowed')}>
					<span class="icon">🔄</span>
					{#if sidebarOpen}<span>Borrow Items</span>{/if}
				</li>


				<li class:active={currentPage === 'users'}
					on:click={() => goTo('users')}>
					<span class="icon">👥</span>
					{#if sidebarOpen}<span>Users</span>{/if}
				</li>

				<li class:active={currentPage === 'settings'}
					on:click={() => goTo('settings')}>
					<span class="icon">⚙</span>
					{#if sidebarOpen}<span>Settings</span>{/if}
				</li>
			</ul>
		</aside>

		
		<main class="content">

			
			{#if currentPage === 'dashboard'}
				<h1>Dashboard</h1>

				<div class="cards">
					<div class="card green">
						<p>Borrowed Items</p>
					</div>

					<div class="card orange">
						<p>Low Stock</p>
					</div>

					<div class="card red">
						<p>Out of Stock</p>
					</div>
				</div>
			{/if}

	
			{#if currentPage === 'products'}
				<h1>Products</h1>
				<p>This is the product management section.</p>
			{/if}

			
			{#if currentPage === 'borrowed'}
				<h1>Borrow Items</h1>
			
			{/if}

			
			
			{#if currentPage === 'users'}
				<h1>Users</h1>
				<p>User management section.</p>
			{/if}

		
			{#if currentPage === 'settings'}
				<h1>Settings</h1>
				<p>System settings section.</p>
			{/if}

		</main>

	</div>
</div>

<style>
	.layout {
		height: 100vh;
		display: flex;
		flex-direction: column;
		font-family: 'Segoe UI', Arial, sans-serif;
	}

	
	.header {
		background: linear-gradient(90deg, #1e3a8a, #2563eb);
		color: white;
		padding: 15px 20px;
		display: flex;
		align-items: center;
		gap: 15px;
	}

	.toggle-btn {
		background: transparent;
		border: none;
		color: white;
		font-size: 22px;
		cursor: pointer;
	}

	.body {
		flex: 1;
		display: flex;
		overflow: hidden;
	}

	.sidebar {
		width: 220px;
		background: #0f172a;
		color: white;
		transition: 0.3s;
		padding-top: 20px;
	}

	.sidebar.collapsed {
		width: 70px;
	}

	.sidebar ul {
		list-style: none;
		padding: 0;
		margin: 0;
	}

	.sidebar li {
		display: flex;
		align-items: center;
		gap: 15px;
		padding: 12px 20px;
		cursor: pointer;
		transition: 0.3s;
	}

	.sidebar li:hover {
		background: #1e293b;
	}

	.sidebar li.active {
		background: #2563eb;
	}

	.icon {
		font-size: 18px;
	}


	.content {
		flex: 1;
		padding: 25px;
		background: #f1f5f9;
		overflow-y: auto;
	}


	.cards {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
		gap: 15px;
	}

	.card {
		padding: 20px;
		border-radius: 10px;
		color: white;
		text-align: center;
		font-weight: bold;
		box-shadow: 0 4px 10px rgba(0,0,0,0.1);
	}

	.green { background: #16a34a; }
	.orange { background: #f59e0b; }
	.red { background: #dc2626; }


	.activity {
		background: white;
		padding: 15px;
		border-radius: 10px;
		list-style: none;
		box-shadow: 0 4px 10px rgba(0,0,0,0.05);
	}


	@media (max-width: 768px) {
		.sidebar {
			position: absolute;
			height: 100%;
			z-index: 10;
		}
	}
</style>
