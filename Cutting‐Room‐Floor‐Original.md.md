<html><body>
<!--StartFragment--><html><head></head><body><h1>Time Emerges from Causal Reconstruction: The Cutting Room Floor</h1>
<h2>This section is central to understanding Big Quilt Theory</h2>
<p><strong>Historical note:</strong> These ideas were developed in the 1990s through discussions at the Beehive coffee house with Alex Wilce, John Ivancovich, and others. The "cutting room floor" metaphor and the film editor problem are from that era.</p>
<hr>
<h2>The Film Editor Problem</h2>
<h3>The Setup</h3>
<p><strong>You are a film editor. Someone has vandalized the master copy of a film, cutting it into tiny pieces—each individual frame is in many small pieces, scattered randomly.</strong></p>
<p><strong>Your job:</strong> Reconstruct the original movie from these fragments.</p>
<p><strong>How do you do it?</strong></p>
<ol>
<li> First, assemble individual frames like a jigsaw puzzle. If some piece looks like it might fit but you're not sure, flag it until you get more information.  (To make this more like timespace we would allow stretching of pieces as well as translation and rotation to make them fit)<li>
<li><strong>Once you have reassembled the frames, look for continuity:</strong> Adjacent frames should have similar content</li>
<li><strong>Follow action to reconstruct shots:</strong> An arm moving from left to right in frame N should continue moving in frame N+1</li>
<li>Once you have sequences with no cuts, you have to figure out how the sequences go.  <strong>Causal consistency:</strong> If a glass breaks in one frame, it should be unbroken in earlier frames, broken in later frames</li>
<li><strong>Build narrative:</strong> Simpler scenes (establishing shots) likely come first, complex action later</li>
</ol>
<p><strong>You get good at this.</strong></p>
<p>Then, the producer tries to trick you:</p>
<p><strong>"Here's a new project:" But what she doesn't tell you is that someone randomly generated millions of film frames—pure noise, no original movie. Can you 'reconstruct' it?</strong></p>
<h3>The Surprising Result</h3>
<p><strong>You apply the same technique:</strong></p>
<ul>
<li>Sort frames by similarity</li>
<li>Connect frames with smooth transitions</li>
<li>Build causal chains (simple → complex)</li>
<li>Reject frames that don't fit anywhere</li>
</ul>
<p><strong>What emerges:</strong></p>
<ol>
<li><strong>One large connected sequence</strong> (the "giant component" from <a href="https://en.wikipedia.org/wiki/Random_graph">random graph theory</a> - a coherent movie! This is the physical universe.</li>
<li><strong>Many small disconnected fragments</strong> - leftover pieces that don't connect to the main narrative. These go back on the cutting room floor.</li>
<li>Some number of small starter pieces that fit together but don't connect to the giant component. If you keep building the giant component they might fit in somehow, eventually.  
</ol>
<p><strong>The movie has a plot, characters, structure—even though it was assembled from random frames!</strong></p>
<p>The structure is <strong>emergent from the reconstruction process</strong>, not pre-existing.</p>
<hr>
<h2>Mathematical Formulation: <a href="https://en.wikipedia.org/wiki/Random_graph">Random Graph Theory</a></h2>
<h3>Erdős-Rényi Random Graphs</h3>
<p><strong>Model:</strong></p>
<ul>
<li>N vertices (nodes)</li>
<li>Each pair connected by edge with independent probability p</li>
<li>Graph G(N, p) is random</li>
</ul>
<p><strong>Phase transition at critical p_c:</strong></p>
<p><strong>Below p_c (sparse connections):</strong></p>
<ul>
<li>Graph is fragmented</li>
<li>Many small disconnected components</li>
<li>Largest component has O(log N) vertices</li>
</ul>
<p><strong>Above p_c (dense connections):</strong></p>
<ul>
<li><strong>Giant component emerges</strong> containing Θ(N) vertices</li>
<li>Most vertices connected in single large cluster</li>
<li>Small fragments remain disconnected</li>
</ul>
<p><strong>Critical point:</strong> p_c = 1/N</p>
<h3>Physical Universe as Giant Component</h3>
<p><strong>Apply to spacetime patches:</strong></p>
<ul>
<li><strong>Vertices:</strong> Individual 4D patches from the library (random, no pre-existing structure)</li>
<li><strong>Edges:</strong> Two patches connect if boundaries match within tolerance</li>
<li><strong>Probability p:</strong> How selective are the boundary matching criteria?</li>
</ul>
<p><strong>Below p_c:</strong> Patches too different, universe fragments into disconnected bubbles</p>
<p><strong>Above p_c:</strong> <strong>Giant component emerges</strong> - one large connected spacetime we call "the physical universe"</p>
<p><strong>The leftover fragments:</strong> Possible patches that exist in the library but don't connect to our universe. They're real (in the sense of existing in the configuration space), but not part of our physical reality. <strong>Back to the cutting room floor.</strong></p>
<h3>Why One Universe?</h3>
<p><strong>Question:</strong> Why do we observe a single connected spacetime, not many disconnected regions?</p>
<p><strong>Answer:</strong> We are observers within the giant component!</p>
<ul>
<li>To be an observer requires complexity</li>
<li>Complexity requires many connected patches (long causal chains)</li>
<li>Only the giant component has sufficient connectivity</li>
<li>Small disconnected fragments can't support observers</li>
</ul>
<p><strong>Anthropic selection:</strong> We observe the giant component because we <strong>must be</strong> in the giant component to exist as observers.</p>
<hr>
<h2>Action Extremization and Time Direction</h2>
<h3>The Key Insight: Extremization, Not Optimization</h3>
<p><strong>Standard variational principle:</strong></p>
<pre><code>δS = 0  (action is stationary)
</code></pre>
<p>This means S is at a <strong>local extremum</strong> (maximum, minimum, or saddle point), not necessarily a global optimum.</p>
<p><strong>Critical observation:</strong></p>
<p>If H(t) extremizes action S with time running forward (t → t+δt), then <strong>H(-t) also extremizes S</strong> with time running backward.</p>
<p><strong>Mathematical reason:</strong></p>
<p>Action integrals are typically time-symmetric:</p>
<pre><code>S = ∫ L(q, q̇, t) dt
</code></pre>
<p>Reversing time t → -t and reversing velocities q̇ → -q̇ leaves S unchanged (for most Lagrangians).</p>
<p><strong>Consequence:</strong></p>
<p>For every <strong>forward-time</strong> solution (simple past → complex present → unknown future), there exists a <strong>backward-time</strong> solution (unknown past ← complex present ← simple future).</p>
<h3>Choosing the Time Direction</h3>
<p><strong>How do we decide which solution is "physical"?</strong></p>
<p><strong>The reconstruction principle:</strong></p>
<p>Given present evidence E, we reconstruct the <strong>most probable history</strong> H by maximizing:</p>
<pre><code>P(H|E) ∝ P(E|H) × P(H)
</code></pre>
<p><strong>The prior P(H) encodes our causal assumptions:</strong></p>
<ol>
<li><strong>Simplicity in the past:</strong> Early states have low Kolmogorov complexity K(S_past) &lt;&lt; K(S_present)</li>
<li><strong>Complexity in the present:</strong> Current state has high K due to accumulated information</li>
<li><strong>Openness to the future:</strong> Future states uncertain (high entropy distribution)</li>
</ol>
<p><strong>This prior strongly favors one time direction:</strong></p>
<pre><code>K(S_t₁) &lt; K(S_t₂) &lt; K(S_t₃)  for  t₁ &lt; t₂ &lt; t₃
</code></pre>
<p>Histories running "backward" (complexity decreasing) get exponentially suppressed in P(H).</p>
<h3>Time's Arrow from Inference</h3>
<p><strong>The arrow of time is the direction of causal reconstruction.</strong></p>
<ul>
<li><strong>Backward in time:</strong> We infer causes from effects (deterministic reconstruction)</li>
<li><strong>Forward in time:</strong> Effects arise from causes + randomness (probabilistic prediction)</li>
</ul>
<p><strong>Not because:</strong></p>
<ul>
<li>❌ Thermodynamic entropy increases (this is a consequence, not a cause)</li>
<li>❌ Universe expands (expansion is time-directed, doesn't explain direction)</li>
<li>❌ Weak force violates CP (tiny effect, can't explain macroscopic arrow)</li>
</ul>
<p><strong>But because:</strong></p>
<ul>
<li>✓ We reconstruct history to minimize complexity of initial conditions</li>
<li>✓ We allow R-processes (measurements) going forward, adding random information</li>
<li>✓ Only one direction (simple → complex) is self-consistent</li>
</ul>
<p><strong>Time is an emergent structure from causal inference, not a fundamental container.</strong></p>
<hr>
<h2>Consequences: Forward vs Backward in Time</h2>
<h3>Forward Prediction (Into Future)</h3>
<p><strong>Given:</strong> Present state S_now
<strong>Predict:</strong> Future state S_future</p>
<p><strong>Problem:</strong> Quantum mechanics gives probabilities, not certainties.</p>
<pre><code>P(S_future | S_now) = |⟨S_future|U(t)|S_now⟩|²
</code></pre>
<p><strong>Multiple possible futures:</strong></p>
<ul>
<li>Branch A: Measurement outcome "0"</li>
<li>Branch B: Measurement outcome "1"</li>
<li>Both are possible; R-process decides randomly</li>
</ul>
<p><strong>Can't predict which branch!</strong> Can only give probabilities.</p>
<h3>Backward Reconstruction (Into Past)</h3>
<p><strong>Given:</strong> Present state S_now
<strong>Reconstruct:</strong> Past state S_past</p>
<p><strong>Solution:</strong> Find history H that maximizes P(H|S_now).</p>
<p><strong>Typically unique answer:</strong></p>
<pre><code>S_past = argmax_S P(S → S_now)
</code></pre>
<p><strong>Why unique?</strong></p>
<p>Most histories that <strong>could</strong> lead to S_now are exponentially unlikely (require fine-tuning).</p>
<p>Only one history H* is "generic" (natural, simple initial conditions).</p>
<p><strong>This is what detectives/historians/physicists actually do!</strong></p>
<h3>The Asymmetry</h3>

Direction | Type | Structure
-- | -- | --
Past | Retrodiction | Deterministic (unique most-probable history)
Future | Prediction | Probabilistic (multiple possible outcomes)


<p><strong>This asymmetry is fundamental to Big Quilt assembly:</strong></p>
<ul>
<li>Patches added in past: fixed by boundary matching + action extremization</li>
<li>Patches added in future: open (multiple valid choices, R-processes decide)</li>
</ul>
<p><strong>The "block universe" view (all of spacetime exists eternally) is wrong:</strong></p>
<ul>
<li>Past: solid (reconstructed, high confidence)</li>
<li>Present: evidence (what we have access to)</li>
<li>Future: fluid (multiple possibilities; quantum superposition of possible futures is like a plan for the future with many contingencies. We can predict some future evolution by the U-process but the R-process choices are not yet determined)</li>
</ul>
<hr>
<h2>The Cutting Room Floor: What Gets Left Behind</h2>
<h3>Not All Patches Make It Into the Movie</h3>
<p><strong>From the infinite library:</strong></p>
<ul>
<li>Most patches are random noise (high K-complexity, no structure)</li>
<li>Some patches have structure but don't match boundaries of existing assembly</li>
<li><strong>A few patches</strong> connect into the giant component (our universe)</li>
</ul>
<p><strong>The giant component ≈ 0.001% of total patches?</strong> (Very rough estimate—depends on matching criteria)</p>
<p><strong>The remaining 99.999%:</strong> Back to the cutting room floor. These patches "exist" in the library but aren't part of physical spacetime.</p>
<h3>What Are These Leftover Patches?</h3>
<p><strong>Speculation:</strong></p>
<ol>
<li><strong>Unrealized possibilities:</strong> Quantum branches not taken (many-worlds that didn't get amplified)</li>
<li><strong>Inconsistent configurations:</strong> Violate conservation laws, causality, etc.</li>
<li><strong>Isolated fragments:</strong> Too disconnected to join giant component</li>
<li><strong>Alternative physics:</strong> Patches with different constants, laws, dimensionality</li>
</ol>
<p><strong>Do they "exist"?</strong></p>
<ul>
<li><strong>Mathematically:</strong> Yes (they're in the configuration space)</li>
<li><strong>Physically:</strong> No (not part of our causal structure)</li>
<li><strong>Philosophically:</strong> Depends on your ontological commitments!</li>
</ul>
<h3>The Multiverse Connection</h3>
<p><strong>If there are multiple giant components</strong> (multiple connected clusters above the percolation threshold):</p>
<ul>
<li>Each is a separate "universe"</li>
<li>Different physics possible in each</li>
<li>No causal connection between them</li>
<li>We observe one because we're in one</li>
</ul>
<p><strong>Eternal inflation</strong> might be this: multiple giant components emerging from random patch library.</p>
<hr>
<h2>Connection to Quantum Mechanics: Delayed Choice Experiments</h2>
<h3>Wheeler's Delayed Choice</h3>
<p><strong>Experiment:</strong></p>
<ol>
<li>Photon passes through double-slit apparatus</li>
<li>Detectors arranged to measure "which slit" OR "interference pattern"</li>
<li><strong>Choice of measurement made after photon passes slits</strong></li>
</ol>
<p><strong>Question:</strong> Did the photon "really" go through one slit or both?</p>
<p><strong>Standard interpretation:</strong> The photon was in superposition; measurement collapses wavefunction "retroactively"</p>
<p><strong>Big Quilt interpretation:</strong></p>
<p>Before final measurement:</p>
<ul>
<li>Multiple patch assemblies H₁ (photon through slit A) and H₂ (photon through slit B) are compatible with evidence</li>
<li>Both contribute to path integral with comparable amplitudes</li>
<li>No unique "history" yet</li>
</ul>
<p>After measurement:</p>
<ul>
<li>New evidence E' (measurement outcome)</li>
<li>Now only H₁ consistent with E ∪ E'</li>
<li>We <strong>reconstruct</strong> a unique history including definite path through slit</li>
<li>The measurement didn't "collapse" anything—it provided additional boundary conditions for reconstruction</li>
</ul>
<p><strong>The past is constructed from the present, not pre-existing!</strong></p>
<h3>The Path Integral Formulation</h3>
<p><strong>Feynman's path integral:</strong></p>
<pre><code>⟨x_f, t_f | x_i, t_i⟩ = ∫ D[x(t)] e^{iS[x]/ℏ}
</code></pre>
<p>Sum over <strong>all possible paths</strong> from initial to final state.</p>
<p><strong>Standard interpretation:</strong> All paths are "real" in some sense; they interfere quantum mechanically.</p>
<p><strong>Big Quilt interpretation:</strong></p>
<ul>
<li>Paths are <strong>candidate assemblies</strong> of patches between initial and final boundaries</li>
<li>e^{iS/ℏ} is the weight (amplitude) of each assembly</li>
<li>Most assemblies have high action S → phases cancel (destructive interference)</li>
<li><strong>One assembly (the classical path) has extremal S</strong> → dominant contribution (constructive interference)</li>
</ul>
<p><strong>But this sum is computed from present knowledge of initial and final boundaries!</strong></p>
<p>The "sum over histories" is a <strong>reconstruction algorithm</strong>, not a physical process happening "as the photon travels."</p>
<hr>
<h2>Historical Contingency: Small Changes, Big Differences</h2>
<h3>Sensitivity to Evidence</h3>
<p><strong>If present evidence E changes slightly → reconstructed past H can change dramatically</strong></p>
<p><strong>Example: Archaeological discovery</strong></p>
<ul>
<li><strong>Before discovery:</strong> Best reconstruction H₁ says "Ancient civilization X had no writing"</li>
<li><strong>After finding clay tablets:</strong> Best reconstruction H₂ says "Civilization X had sophisticated writing system"</li>
<li>The "past" changed when new evidence appeared!</li>
</ul>
<p><strong>Not because the actual past changed</strong> (if it exists independently), but because our <strong>reconstruction</strong> updated.</p>
<h3>Information Loss = History Loss</h3>
<p><strong>When information is destroyed:</strong></p>
<ul>
<li>Records burned in library fire</li>
<li>Bits erased from hard drive</li>
<li><strong>Information falls into black hole</strong></li>
</ul>
<p><strong>Effect on reconstruction:</strong></p>
<p>Multiple histories H₁, H₂, H₃ now equally probable (can't distinguish without lost information).</p>
<p><strong>The past becomes uncertain!</strong></p>
<p><strong>In Big Quilt terms:</strong></p>
<ul>
<li>Lost information = missing boundary data</li>
<li>Multiple patch assemblies now satisfy remaining constraints</li>
<li>No unique history reconstructible</li>
</ul>
<p><strong>Black hole information paradox resolved:</strong></p>
<p>Information isn't "lost"—it's encoded on the horizon (boundary).</p>
<p>Future observers outside the horizon can reconstruct the full history from horizon data.</p>
<p>But observers falling into the black hole experience a <strong>different reconstruction</strong> of history (from their boundary conditions).</p>
<p><strong>Both reconstructions are valid relative to their evidence!</strong></p>
<hr>
<h2>Implications for Cosmology</h2>
<h3>The Big Bang as Simplest Boundary Condition</h3>
<p><strong>Observation:</strong> Universe appears to have emerged from very simple, homogeneous initial state (CMB nearly uniform).</p>
<p><strong>Standard interpretation:</strong> The Big Bang was the actual beginning; universe evolved from simple to complex.</p>
<p><strong>Big Quilt interpretation:</strong></p>
<p>Given present evidence (complex universe with structure), we reconstruct a <strong>unique simplest past state</strong> that could lead to present.</p>
<p><strong>That reconstruction is "the Big Bang":</strong></p>
<ul>
<li>Low entropy initial state</li>
<li>High symmetry (homogeneity, isotropy)</li>
<li>Simple boundary conditions</li>
</ul>
<p><strong>But was there "really" a Big Bang?</strong></p>
<p>Or is it just the <strong>optimal reconstruction</strong> given:</p>
<ol>
<li>Present complex state</li>
<li>Requirement that past be simpler than present</li>
<li>Action extremization</li>
</ol>
<p><strong>Testable difference:</strong> If we discover evidence contradicting Big Bang model (e.g., structures older than 13.8 Gyr), we'd reconstruct a different "past."</p>
<p>The past is a <strong>model</strong>, not a directly observed fact.</p>
<h3>The Heat Death as Final Boundary Condition</h3>
<p><strong>Thermodynamics predicts:</strong> Universe → maximum entropy (heat death).</p>
<p><strong>Big Quilt interpretation:</strong></p>
<p>Heat death is the <strong>simplest future state</strong> we can predict from present.</p>
<p>But:</p>
<ul>
<li>Future is open (probabilistic, not deterministic)</li>
<li>R-processes can create unexpected complexity</li>
<li>New information might drive universe away from simple equilibrium</li>
</ul>
<p><strong>Heat death is an asymptotic reconstruction assuming:</strong></p>
<ol>
<li>No further R-processes (no new information)</li>
<li>Only U-processes and C-processes (reversible/consolidating)</li>
<li>Action extremization favors equilibrium</li>
</ol>
<p><strong>If assumptions wrong, reconstruction changes!</strong></p>
<hr>
<h2>The Block Universe Illusion</h2>
<h3>What's Wrong with Eternalism</h3>
<p><strong>Block universe (eternalism):</strong></p>
<ul>
<li>All of spacetime exists timelessly</li>
<li>Past, present, future equally "real"</li>
<li>Time is just another dimension (no flow)</li>
</ul>
<p><strong>Problems:</strong></p>
<ol>
<li><strong>Where does randomness come from?</strong> If block pre-exists, everything determined.</li>
<li><strong>Why do we experience "now"?</strong> All moments should be equivalent.</li>
<li><strong>How do we have free will?</strong> Future already exists.</li>
</ol>
<h3>The Reconstructed Block</h3>
<p><strong>Big Quilt alternative:</strong></p>
<ul>
<li><strong>Present:</strong> Objectively real (the evidence E we have access to)</li>
<li><strong>Past:</strong> Reconstructed history H = argmax P(H|E) (solid, but model-dependent)</li>
<li><strong>Future:</strong> Open probability distribution P(F|E) (fluid, not yet determined)</li>
</ul>
<p><strong>Time structure:</strong></p>
<pre><code>Fixed reconstruction ← Present evidence → Open possibilities
      H(past)              E(now)              {F₁, F₂, F₃...}
</code></pre>
<p><strong>This resolves the problems:</strong></p>
<ol>
<li><strong>Randomness:</strong> R-processes going forward create genuinely new information</li>
<li><strong>"Now":</strong> Present is privileged (it's the boundary condition for reconstruction)</li>
<li><strong>Free will:</strong> Future genuinely open (choices affect which branch gets selected)</li>
</ol>
<p><strong>The "block" only exists as a reconstruction!</strong></p>
<p>Each moment reconstructs its own past based on present evidence.</p>
<p>Future moments will reconstruct their pasts (including our present) based on <em>their</em> evidence.</p>
<p><strong>There is no single, timeless 4D block—there is a continually updated reconstruction.</strong></p>
<hr>
<h2>Technical Formalism: Bayesian Reconstruction</h2>
<h3>The Reconstruction Algorithm</h3>
<p><strong>Input:</strong> Present evidence E (state of all observable patches)</p>
<p><strong>Output:</strong> Most probable history H</p>
<p><strong>Method:</strong></p>
<ol>
<li>
<p><strong>Define prior P(H):</strong> Encode causal assumptions</p>
<pre><code>P(H) ∝ exp(-K(H_initial)/k)  (simple initial conditions preferred)
</code></pre>
</li>
<li>
<p><strong>Compute likelihood P(E|H):</strong> How probable is evidence given history?</p>
<pre><code>P(E|H) = (1 if H consistent with E, 0 otherwise) × (quality of match)
</code></pre>
</li>
<li>
<p><strong>Apply Bayes' rule:</strong></p>
<pre><code>P(H|E) ∝ P(E|H) × P(H)
</code></pre>
</li>
<li>
<p><strong>Maximize:</strong></p>
<pre><code>H* = argmax_H P(H|E)
</code></pre>
</li>
</ol>
<p><strong>This is exactly what historians/detectives do!</strong></p>
<h3>Connection to Action Extremization</h3>
<p><strong>Action principle:</strong></p>
<pre><code>δS = 0  (find stationary point)
</code></pre>
<p><strong>Bayesian principle:</strong></p>
<pre><code>δ(-log P(H|E)) = 0  (maximize probability)
</code></pre>
<p><strong>If we identify:</strong></p>
<pre><code>S[H] = -ℏ log P(H|E)
</code></pre>
<p><strong>Then action extremization = probability maximization!</strong></p>
<p><strong>Physical meaning:</strong></p>
<p>Action S[H] is the "surprise" (information-theoretic cost) of history H.</p>
<p>Extremizing S minimizes surprise → finds most "natural" history.</p>
<p><strong>This unifies:</strong></p>
<ul>
<li>Classical mechanics (least action principle)</li>
<li>Quantum mechanics (path integral, sum over histories)</li>
<li>Statistical inference (maximum likelihood estimation)</li>
<li>Historical reconstruction (finding most probable narrative)</li>
</ul>
<p><strong>All are the same mathematical operation: Bayesian inference on causal structures.</strong></p>
But:
Maximization *also* leads to stable history.  The Universe can select for maximum information content. Overall history seems "miraculous" (very improbable!)

<p>are we maximizing complexity or minimizing it?  My answer: Forward in time evolution maximizes complexity, backward in time evolution minimizes it.
Both paths work!  That's why time inversion symmetry works; it's the same Lagrangian either way but futureward evolution complicates the Universe and pastward devolution simplifies it.
<hr>
<h2>Why This Is Central to Big Quilt Theory</h2>
<h3>Time from Assembly, Not Vice Versa</h3>
<p><strong>Standard view:</strong></p>
<ol>
<li>Time exists as a dimension</li>
<li>Physical processes happen "in time"</li>
<li>Spacetime is the stage; physics is the play</li>
</ol>
<p><strong>Big Quilt view:</strong></p>
<ol>
<li>Patches have no inherent time labels</li>
<li>Time ordering emerges from causal reconstruction</li>
<li>Spacetime IS the physics (assembly of patches with causal structure)</li>
</ol>
<p><strong>Time is not a container—it's a relationship between patches determined by boundary matching and action extremization.</strong></p>
<h3>This Explains:</h3>
<ol>
<li>
<p><strong>Arrow of time:</strong> Direction of increasing K-complexity (simple causes → complex effects)</p>
</li>
<li>
<p><strong>Quantum measurement:</strong> Multiple patches fit; measurement forces choice; creates new information going forward.  Choices appear locally random within constraints because maximum information from a process is a random sequence of data.</p>
</li>
<li>
<p><strong>Delayed choice:</strong> Measurement provides new boundary conditions; changes reconstructed history</p>
</li>
<li>
<p><strong>Block universe paradox:</strong> No timeless block; only present evidence + reconstruction</p>
</li>
<li>
<p><strong>Free will:</strong> Future open because R-processes genuinely random</p>
</li>
<li>
<p><strong>Anthropic principle:</strong> We're in the giant component (only place observers can exist)</p>
</li>
<li>
<p><strong>Multiverse:</strong> Multiple giant components = disconnected universes</p>
</li>
<li>
<p><strong>Information paradoxes:</strong> Information on boundaries determines interior history</p>
</li>
</ol>
<h3>The Cutting Room Floor Philosophy</h3>
<p><strong>Most of reality is on the cutting room floor.</strong></p>
<p>The infinite library contains vastly more patches than fit into any single coherent assembly.</p>
<p>We observe the <strong>giant component</strong> that emerged from the reconstruction process.</p>
<p>But the other patches aren't "unreal"—they're just <strong>not part of our causal structure</strong>.</p>
<p><strong>They exist as possibilities that didn't get selected.</strong></p>
<p>Like the frames left on the cutting room floor after editing a movie.</p>
<p>The movie (our universe) is coherent, structured, narrative.</p>
<p>The leftover frames are just... noise.</p>
<p><strong>But given different evidence, we'd reconstruct a different movie!</strong></p>
<hr>
<h2>Acknowledgments for This Section</h2>
<p>These ideas developed through conversations in the 1990s at the Beehive coffee house, particularly with:</p>
<ul>
<li><strong>Alex Wilce:</strong> Discussions on causal structure, quantum foundations, and time</li>
<li><strong>John Ivancovich:</strong> Mathematical formalism, random graph theory connections</li>
<li>[Others to be added]</li>
</ul>
<p>The "cutting room floor" metaphor originated in these discussions.</p>
<p>The connection to Erdős-Rényi random graphs and percolation theory came later as the mathematics was formalized.</p>
<hr>
<h2>Summary: The Core Insight</h2>
<p><strong>The universe is not a pre-existing 4D block that we discover.</strong></p>
<p><strong>The universe is the movie we reconstruct from random frames on the cutting room floor.</strong></p>
<ul>
<li>Most frames don't fit anywhere (back to the floor)</li>
<li>Some frames connect into small sequences (disconnected fragments)</li>
<li><strong>A giant connected sequence emerges</strong> (the observable universe)</li>
</ul>
<p><strong>Time is the ordering we impose to maximize narrative coherence.</strong></p>
<ul>
<li>Backward: deterministic reconstruction (find simple causes)</li>
<li>Forward: probabilistic prediction (allow random R-processes)</li>
</ul>
<p><strong>The past is a model, not a memory.</strong></p>
<p>We reconstruct history from present evidence using:</p>
<ul>
<li>Causal consistency (causes precede effects)</li>
<li>Simplicity (minimize K-complexity of initial conditions)</li>
<li>Action extremization (find natural paths)</li>
</ul>
<p><strong>This resolves:</strong></p>
<ul>
<li>Why time has an arrow</li>
<li>Why quantum mechanics is probabilistic forward, deterministic backward</li>
<li>Why delayed choice experiments "change the past"</li>
<li>Why the block universe view fails</li>
<li>How the universe can be deterministic globally yet random locally</li>
</ul>
<p><strong>The cutting room floor contains infinite unrealized possibilities.</strong></p>
<p>We live in the movie that assembled itself from random pieces.</p>
<p>And we're discovering that the plot makes sense.</p>
<hr>
<p><strong>END OF SECTION</strong></p></body></html><!--EndFragment-->
</body>
</html>