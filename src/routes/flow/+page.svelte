<script>
	import { SvelteFlow } from '@xyflow/svelte';

	import '@xyflow/svelte/dist/style.css';

	let nodes = $state.raw([
		{
			id: '1',
			position: { x: 0, y: 0 },
			data: {
				label: 'Test Node 1',
				nodeType: 'send_message',
				color: '#4f46e5',
				channel: 'whatsapp',
				message: 'Hello!',
				fallback: {
					decision: 'optimistic',
					order: [],
					preference_source: 'smart'
				}
			}
		},
		{
			id: '2',
			position: { x: 0, y: 100 },
			data: {
				label: 'Test Node 2',
				nodeType: 'end',
				color: '#dc2626'
			}
		}
	]);

	let edges = $state.raw([{ id: 'e1-2', source: '1', target: '2' }]);

	// Node types from the RadFlow schema
	const nodeTypes = [
		{ type: 'send_message', label: 'Send Message', color: '#4f46e5' },
		{ type: 'wait', label: 'Wait', color: '#0891b2' },
		{ type: 'branch', label: 'Branch', color: '#7c3aed' },
		{ type: 'notify_agent', label: 'Notify Agent', color: '#db2777' },
		{ type: 'end', label: 'End', color: '#dc2626' }
	];

	let nodeIdCounter = $state(3);
	let showJsonPanel = $state(false);

	// Get selected node data dynamically - store just the ID
	let selectedNodeId = $state(null);
	let selectedNodeData = $derived(
		selectedNodeId ? nodes.find((n) => n.id === selectedNodeId) : null
	);

	// Generate workflow JSON from nodes and edges
	let workflowJson = $derived({
		workflow_id: 'workflow-1',
		version: '0.7.0',
		name: 'Untitled Workflow',
		description: 'Created with RadFlow Builder',
		metadata: {
			created_at: new Date().toISOString(),
			updated_at: new Date().toISOString()
		},
		initial_step: nodes.length > 0 ? nodes[0].id : null,
		steps: nodes.map((node) => {
			const step = {
				id: node.id,
				name: node.data.label,
				type: node.data.nodeType || 'send_message'
			};

			// Add send_message specific properties
			if (node.data.nodeType === 'send_message') {
				if (node.data.channel) step.channel = node.data.channel;
				if (node.data.message) step.message = node.data.message;
				if (
					node.data.fallback &&
					(node.data.fallback.order?.length > 0 ||
						node.data.fallback.decision !== 'optimistic' ||
						node.data.fallback.preference_source !== 'smart')
				) {
					step.fallback = node.data.fallback;
				}
			}

			// Add next step if connected
			if (edges.some((e) => e.source === node.id)) {
				step.next = edges.find((e) => e.source === node.id)?.target;
			}

			return step;
		})
	});

	function toggleJsonPanel() {
		showJsonPanel = !showJsonPanel;
	}

	function copyJsonToClipboard() {
		const json = JSON.stringify(workflowJson, null, 2);
		navigator.clipboard.writeText(json);
	}

	// Handle node selection
	function onNodeClick(event) {
		// SvelteFlow passes the node directly, not in event.detail
		const node = event.node || event.detail?.node || event;
		selectedNodeId = node.id;
	}

	// Handle pane click (deselect)
	function onPaneClick() {
		selectedNodeId = null;
	}

	// Drag and drop handlers
	function onDragStart(event, nodeType) {
		event.dataTransfer.setData('application/svelteflow', JSON.stringify(nodeType));
		event.dataTransfer.effectAllowed = 'move';
	}

	function onDrop(event) {
		event.preventDefault();

		const data = event.dataTransfer.getData('application/svelteflow');
		if (!data) return;

		const nodeType = JSON.parse(data);
		const flowBounds = event.currentTarget.getBoundingClientRect();

		// Calculate position relative to the flow canvas
		const position = {
			x: event.clientX - flowBounds.left - 250, // Adjust for left panel width
			y: event.clientY - flowBounds.top
		};

		// Initialize node data based on type
		let nodeData = {
			label: nodeType.label,
			nodeType: nodeType.type,
			color: nodeType.color
		};

		// Add type-specific properties
		if (nodeType.type === 'send_message') {
			nodeData = {
				...nodeData,
				channel: 'whatsapp',
				message: '',
				fallback: {
					decision: 'optimistic',
					order: [],
					preference_source: 'smart'
				}
			};
		}

		// Create new node
		const newNode = {
			id: `node-${nodeIdCounter++}`,
			type: 'default',
			position,
			data: nodeData
		};

		nodes = [...nodes, newNode];
	}

	function onDragOver(event) {
		event.preventDefault();
		event.dataTransfer.dropEffect = 'move';
	}
</script>

<div class="workflow-builder">
	<!-- Left Panel: Node Palette -->
	<aside class="node-palette">
		<h2>Nodes</h2>
		<div class="node-list">
			{#each nodeTypes as nodeType}
				<div
					class="node-item"
					draggable="true"
					ondragstart={(e) => onDragStart(e, nodeType)}
					style="border-left: 4px solid {nodeType.color}"
					role="button"
					tabindex="0"
				>
					<div class="node-icon" style="background-color: {nodeType.color}"></div>
					<span>{nodeType.label}</span>
				</div>
			{/each}
		</div>
	</aside>

	<!-- Middle: SvelteFlow Canvas and JSON Panel -->
	<div class="main-area">
		<div class="flow-canvas-container" class:with-json-panel={showJsonPanel}>
			<main class="flow-canvas" ondrop={onDrop} ondragover={onDragOver}>
				<SvelteFlow bind:nodes bind:edges onnodeclick={onNodeClick} onpaneclick={onPaneClick} />
			</main>

			<!-- JSON Toggle Button -->
			<button class="json-toggle-btn" onclick={toggleJsonPanel} title="Toggle JSON Preview">
				{#if showJsonPanel}
					<span>✕</span>
				{:else}
					<span>{'{ }'}</span>
				{/if}
			</button>
		</div>

		<!-- Bottom JSON Panel -->
		{#if showJsonPanel}
			<div class="json-panel">
				<div class="json-panel-header">
					<h3>Workflow JSON</h3>
					<div class="json-panel-actions">
						<button onclick={copyJsonToClipboard} title="Copy to clipboard"> 📋 Copy </button>
					</div>
				</div>
				<pre class="json-content">{JSON.stringify(workflowJson, null, 2)}</pre>
			</div>
		{/if}
	</div>

	<!-- Right Panel: Properties -->
	<aside class="properties-panel">
		<h2>Properties</h2>
		{#if selectedNodeData}
			<div class="property-section">
				<label>
					<span class="property-label">Node ID</span>
					<input type="text" value={selectedNodeData.id} readonly />
				</label>

				<label>
					<span class="property-label">Label</span>
					<input type="text" bind:value={selectedNodeData.data.label} />
				</label>

				{#if selectedNodeData.data.nodeType}
					<label>
						<span class="property-label">Type</span>
						<input type="text" value={selectedNodeData.data.nodeType} readonly />
					</label>
				{/if}

				<!-- Send Message Properties -->
				{#if selectedNodeData.data.nodeType === 'send_message'}
					<div class="property-divider"></div>
					<h3 class="property-section-title">Message Settings</h3>

					<label>
						<span class="property-label">Channel</span>
						<select bind:value={selectedNodeData.data.channel}>
							<option value="whatsapp">WhatsApp</option>
							<option value="sms">SMS</option>
							<option value="email">Email</option>
							<option value="voice">Voice</option>
							<option value="dynamic">Dynamic</option>
						</select>
					</label>

					<label>
						<span class="property-label">Message</span>
						<textarea
							bind:value={selectedNodeData.data.message}
							placeholder="Enter your message here..."
							rows="4"
						></textarea>
					</label>

					<div class="property-divider"></div>
					<h3 class="property-section-title">Fallback Settings</h3>

					<label>
						<span class="property-label">Fallback Decision</span>
						<select bind:value={selectedNodeData.data.fallback.decision}>
							<option value="optimistic">Optimistic</option>
							<option value="pessimistic">Pessimistic</option>
						</select>
						<span class="property-hint">
							{#if selectedNodeData.data.fallback.decision === 'optimistic'}
								Fallback only on confirmed failure
							{:else}
								Fallback on unconfirmed success too
							{/if}
						</span>
					</label>

					<label>
						<span class="property-label">Preference Source</span>
						<select bind:value={selectedNodeData.data.fallback.preference_source}>
							<option value="user">User</option>
							<option value="business">Business</option>
							<option value="smart">Smart</option>
						</select>
					</label>

					<label>
						<span class="property-label">Fallback Order</span>
						<div class="checkbox-group">
							<label class="checkbox-label">
								<input
									type="checkbox"
									value="whatsapp"
									checked={selectedNodeData.data.fallback.order.includes('whatsapp')}
									onchange={(e) => {
										if (e.target.checked) {
											selectedNodeData.data.fallback.order = [
												...selectedNodeData.data.fallback.order,
												'whatsapp'
											];
										} else {
											selectedNodeData.data.fallback.order =
												selectedNodeData.data.fallback.order.filter((ch) => ch !== 'whatsapp');
										}
									}}
								/>
								WhatsApp
							</label>
							<label class="checkbox-label">
								<input
									type="checkbox"
									value="sms"
									checked={selectedNodeData.data.fallback.order.includes('sms')}
									onchange={(e) => {
										if (e.target.checked) {
											selectedNodeData.data.fallback.order = [
												...selectedNodeData.data.fallback.order,
												'sms'
											];
										} else {
											selectedNodeData.data.fallback.order =
												selectedNodeData.data.fallback.order.filter((ch) => ch !== 'sms');
										}
									}}
								/>
								SMS
							</label>
							<label class="checkbox-label">
								<input
									type="checkbox"
									value="email"
									checked={selectedNodeData.data.fallback.order.includes('email')}
									onchange={(e) => {
										if (e.target.checked) {
											selectedNodeData.data.fallback.order = [
												...selectedNodeData.data.fallback.order,
												'email'
											];
										} else {
											selectedNodeData.data.fallback.order =
												selectedNodeData.data.fallback.order.filter((ch) => ch !== 'email');
										}
									}}
								/>
								Email
							</label>
							<label class="checkbox-label">
								<input
									type="checkbox"
									value="voice"
									checked={selectedNodeData.data.fallback.order.includes('voice')}
									onchange={(e) => {
										if (e.target.checked) {
											selectedNodeData.data.fallback.order = [
												...selectedNodeData.data.fallback.order,
												'voice'
											];
										} else {
											selectedNodeData.data.fallback.order =
												selectedNodeData.data.fallback.order.filter((ch) => ch !== 'voice');
										}
									}}
								/>
								Voice
							</label>
						</div>
					</label>
				{/if}

				<div class="property-divider"></div>

				<div class="property-group">
					<span class="property-label">Position</span>
					<div class="position-inputs">
						<label>
							<span>X:</span>
							<input type="number" bind:value={selectedNodeData.position.x} />
						</label>
						<label>
							<span>Y:</span>
							<input type="number" bind:value={selectedNodeData.position.y} />
						</label>
					</div>
				</div>
			</div>
		{:else}
			<div class="empty-state">
				<p>Select a node to view its properties</p>
			</div>
		{/if}
	</aside>
</div>

<style>
	.workflow-builder {
		display: flex;
		width: 100vw;
		height: 100vh;
		overflow: hidden;
	}

	/* Left Panel: Node Palette */
	.node-palette {
		width: 250px;
		background: #f9fafb;
		border-right: 1px solid #e5e7eb;
		display: flex;
		flex-direction: column;
		overflow-y: auto;
	}

	.node-palette h2 {
		font-size: 1.125rem;
		font-weight: 600;
		padding: 1rem;
		margin: 0;
		border-bottom: 1px solid #e5e7eb;
	}

	.node-list {
		padding: 1rem;
		display: flex;
		flex-direction: column;
		gap: 0.75rem;
	}

	.node-item {
		display: flex;
		align-items: center;
		gap: 0.75rem;
		padding: 0.75rem;
		background: white;
		border: 1px solid #e5e7eb;
		border-radius: 0.375rem;
		cursor: grab;
		transition: all 0.2s;
	}

	.node-item:hover {
		box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
		transform: translateY(-1px);
	}

	.node-item:active {
		cursor: grabbing;
	}

	.node-icon {
		width: 24px;
		height: 24px;
		border-radius: 4px;
	}

	/* Middle: Flow Canvas */
	.main-area {
		flex: 1;
		display: flex;
		flex-direction: column;
		overflow: hidden;
	}

	.flow-canvas-container {
		flex: 1;
		position: relative;
		transition: flex 0.3s ease;
	}

	.flow-canvas-container.with-json-panel {
		flex: 0 0 70%;
	}

	.flow-canvas {
		width: 100%;
		height: 100%;
		position: relative;
		background: #fafafa;
	}

	/* JSON Toggle Button */
	.json-toggle-btn {
		position: absolute;
		bottom: 1rem;
		right: 1rem;
		width: 48px;
		height: 48px;
		border-radius: 50%;
		background: #4f46e5;
		color: white;
		border: none;
		box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
		cursor: pointer;
		display: flex;
		align-items: center;
		justify-content: center;
		font-size: 1.25rem;
		font-weight: 600;
		transition: all 0.2s;
		z-index: 10;
	}

	.json-toggle-btn:hover {
		background: #4338ca;
		box-shadow: 0 6px 16px rgba(0, 0, 0, 0.2);
		transform: translateY(-2px);
	}

	.json-toggle-btn:active {
		transform: translateY(0);
	}

	/* JSON Panel */
	.json-panel {
		flex: 0 0 30%;
		display: flex;
		flex-direction: column;
		background: #1e1e1e;
		border-top: 1px solid #e5e7eb;
		overflow: hidden;
	}

	.json-panel-header {
		display: flex;
		justify-content: space-between;
		align-items: center;
		padding: 0.75rem 1rem;
		background: #2d2d2d;
		border-bottom: 1px solid #3e3e3e;
	}

	.json-panel-header h3 {
		margin: 0;
		font-size: 0.875rem;
		font-weight: 600;
		color: #e5e7eb;
	}

	.json-panel-actions button {
		padding: 0.375rem 0.75rem;
		background: #4f46e5;
		color: white;
		border: none;
		border-radius: 0.25rem;
		font-size: 0.75rem;
		cursor: pointer;
		transition: background 0.2s;
	}

	.json-panel-actions button:hover {
		background: #4338ca;
	}

	.json-content {
		flex: 1;
		margin: 0;
		padding: 1rem;
		overflow: auto;
		font-family: 'Monaco', 'Menlo', 'Courier New', monospace;
		font-size: 0.8125rem;
		line-height: 1.5;
		color: #d4d4d4;
		background: #1e1e1e;
	}

	/* Right Panel: Properties */
	.properties-panel {
		width: 300px;
		background: #f9fafb;
		border-left: 1px solid #e5e7eb;
		display: flex;
		flex-direction: column;
		overflow-y: auto;
	}

	.properties-panel h2 {
		font-size: 1.125rem;
		font-weight: 600;
		padding: 1rem;
		margin: 0;
		border-bottom: 1px solid #e5e7eb;
	}

	.property-section {
		padding: 1rem;
		display: flex;
		flex-direction: column;
		gap: 1rem;
	}

	.property-section label {
		display: flex;
		flex-direction: column;
		gap: 0.375rem;
	}

	.property-label {
		font-size: 0.875rem;
		font-weight: 500;
		color: #374151;
	}

	.property-section input[type='text'],
	.property-section input[type='number'],
	.property-section select,
	.property-section textarea {
		padding: 0.5rem;
		border: 1px solid #d1d5db;
		border-radius: 0.375rem;
		font-size: 0.875rem;
		font-family: inherit;
	}

	.property-section textarea {
		resize: vertical;
		min-height: 80px;
	}

	.property-section select {
		cursor: pointer;
		background: white;
	}

	.property-section input[readonly] {
		background: #f3f4f6;
		color: #6b7280;
	}

	.property-divider {
		height: 1px;
		background: #e5e7eb;
		margin: 0.5rem 0;
	}

	.property-section-title {
		font-size: 0.875rem;
		font-weight: 600;
		color: #111827;
		margin: 0.5rem 0 0.75rem 0;
	}

	.property-hint {
		font-size: 0.75rem;
		color: #6b7280;
		margin-top: 0.25rem;
		font-style: italic;
	}

	.checkbox-group {
		display: flex;
		flex-direction: column;
		gap: 0.5rem;
		margin-top: 0.5rem;
	}

	.checkbox-label {
		display: flex;
		align-items: center;
		gap: 0.5rem;
		font-size: 0.875rem;
		color: #374151;
		cursor: pointer;
	}

	.checkbox-label input[type='checkbox'] {
		width: 16px;
		height: 16px;
		cursor: pointer;
	}

	.property-group {
		display: flex;
		flex-direction: column;
		gap: 0.5rem;
	}

	.position-inputs {
		display: flex;
		gap: 0.5rem;
	}

	.position-inputs label {
		flex: 1;
		display: flex;
		flex-direction: column;
		gap: 0.25rem;
	}

	.position-inputs span {
		font-size: 0.75rem;
		color: #6b7280;
	}

	.position-inputs input {
		padding: 0.375rem;
		border: 1px solid #d1d5db;
		border-radius: 0.375rem;
		font-size: 0.875rem;
	}

	.empty-state {
		padding: 2rem 1rem;
		text-align: center;
		color: #6b7280;
	}

	.empty-state p {
		margin: 0;
		font-size: 0.875rem;
	}
</style>
