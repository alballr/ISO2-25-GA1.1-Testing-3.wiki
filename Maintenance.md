<h1>Diagnostic Report – Maintenance Analysis</h1>

<h2>1. Introduction</h2>
<p>
  This diagnostic report presents the results of a static analysis performed on the project using Maven Site reports.
  The objective is to identify potential maintenance issues, analyze their impact, define priorities, evaluate feasibility,
  and establish a structured maintenance plan.
</p>
<p>
  The analysis is based mainly on <strong>FindBugs</strong> and <strong>PMD</strong> reports generated using:
  <code>mvn clean test site:site</code>
</p>

<hr/>

<h2>2. Exploratory analysis of possible changes</h2>

<h3>2.1 FindBugs analysis (Correctness)</h3>
<p>FindBugs reported one correctness bug in the project:</p>

<ul>
  <li><strong>Bug type:</strong> UR_UNINIT_READ</li>
  <li><strong>Class:</strong> <code>Venue</code></li>
  <li><strong>Priority:</strong> Medium</li>
  <li><strong>Category:</strong> Correctness</li>
</ul>

<p>
  This bug indicates that a class attribute is read before being properly initialized inside the constructor.
  Such a situation may lead to unpredictable runtime behavior and incorrect application logic.
</p>

<h4>Screenshot evidence</h4>

<figure>
  <figcaption><strong>Figure 1 — FindBugs report summary (initial state)</strong></figcaption>
  <img width="1698" height="757" alt="findbugs" src="https://github.com/user-attachments/assets/a6687ec9-41d6-46c4-826b-495aca8369ce" />
</figure>

<figure>
  <figcaption><strong>Figure 2 — FindBugs bug details: UR_UNINIT_READ (Venue)</strong></figcaption>
  <img width="1533" height="871" alt="findbugs_detail" src="https://github.com/user-attachments/assets/ac1b5a5c-e505-47d2-aca7-a6fd7b689a3e" />
</figure>

<hr/>

<h3>2.2 PMD analysis (Maintainability and code quality)</h3>

<p>PMD reported multiple maintainability and style issues across the following classes:</p>
<ul>
  <li><code>Client</code></li>
  <li><code>Main</code></li>
  <li><code>RecommendationService</code></li>
  <li><code>Venue</code></li>
  <li><code>Weather</code></li>
</ul>

<p>The main categories of PMD violations include:</p>
<ul>
  <li>Missing named packages</li>
  <li>Missing curly braces in conditional statements</li>
  <li>Unused imports</li>
  <li>Very short or unclear variable names</li>
  <li>Variables that could be declared <code>final</code></li>
  <li>DD-anomaly warnings related to variable reuse</li>
</ul>

<p>These issues reduce readability and long-term maintainability.</p>

<h4>Screenshot evidence</h4>

<figure>
  <figcaption><strong>Figure 3 — PMD report overview / summary (initial state)</strong></figcaption>
  <img width="1672" height="512" alt="pmd client java" src="https://github.com/user-attachments/assets/cc919a9d-4c69-454f-a882-7243ee15c1ff" />
</figure>

<figure>
  <figcaption><strong>Figure 4 — PMD violations example (Main.java)</strong></figcaption>
  <img width="1692" height="638" alt="pmd main java" src="https://github.com/user-attachments/assets/b881e368-e1d8-4d8e-8aa1-774f2911f423" />
</figure>

<figure>
  <figcaption><strong>Figure 5 — PMD violations example (RecommendationService.java)</strong></figcaption>
  <img width="1676" height="830" alt="pmd RecomendationService java-1" src="https://github.com/user-attachments/assets/04d516c4-4e49-4e5e-b2f0-929938bce6fd" />
</figure>

<figure>
  <figcaption><strong>Figure 6 — PMD violations example (Venue.java and Weather.java)</strong></figcaption>
  <img width="1670" height="322" alt="pmd venue java" src="https://github.com/user-attachments/assets/14b6e1de-a178-488e-a56a-34f4a3d881b0" />
  <img width="1665" height="436" alt="pmd weather java" src="https://github.com/user-attachments/assets/976c26ee-c1ee-490b-ba03-291d597e0aba" />
</figure>

<hr/>

<h2>3. Priority criterion</h2>

<p>The priority of maintenance actions is determined using the following criteria:</p>
<ol>
  <li>Impact on program correctness</li>
  <li>Risk of runtime errors</li>
  <li>Effect on maintainability</li>
  <li>Effort required to apply the change</li>
</ol>

<p><strong>Priority levels:</strong></p>
<ul>
  <li><strong>P1 (High):</strong> Correctness bugs affecting execution</li>
  <li><strong>P2 (Medium):</strong> Structural and maintainability issues</li>
  <li><strong>P3 (Low):</strong> Cosmetic and style improvements</li>
</ul>

<hr/>

<h2>4. Feasibility analysis</h2>

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse:collapse; width:100%;">
  <thead>
    <tr>
      <th>Change</th>
      <th>Type</th>
      <th>Priority</th>
      <th>Feasibility</th>
      <th>Reason</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Fix UR_UNINIT_READ in Venue</td>
      <td>Corrective</td>
      <td>P1</td>
      <td>High</td>
      <td>Localized change, easy to fix</td>
    </tr>
    <tr>
      <td>Add named packages</td>
      <td>Preventive</td>
      <td>P2</td>
      <td>Medium</td>
      <td>Requires moving all classes</td>
    </tr>
    <tr>
      <td>Add curly braces to if statements</td>
      <td>Preventive</td>
      <td>P2</td>
      <td>High</td>
      <td>Mechanical and low risk</td>
    </tr>
    <tr>
      <td>Remove unused imports</td>
      <td>Perfective</td>
      <td>P3</td>
      <td>High</td>
      <td>Simple cleanup</td>
    </tr>
    <tr>
      <td>Rename variables / make final</td>
      <td>Perfective</td>
      <td>P3</td>
      <td>Medium</td>
      <td>Time-consuming and cosmetic</td>
    </tr>
  </tbody>
</table>

<hr/>

<h2>5. Task assignment to developers</h2>

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse:collapse; width:100%;">
  <thead>
    <tr>
      <th>Developer</th>
      <th>Assigned tasks</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Developer A</td>
      <td>Fix FindBugs correctness issue (Venue)</td>
    </tr>
    <tr>
      <td>Developer B</td>
      <td>Structural PMD fixes (packages, braces)</td>
    </tr>
    <tr>
      <td>Developer C</td>
      <td>Code cleanup (unused imports, variable improvements)</td>
    </tr>
  </tbody>
</table>

<p>
  The developer who performed the testing activities is not assigned to implementation tasks.
</p>

<hr/>

<h2>6. Maintenance plan</h2>

<p>Based on priority and feasibility analysis, the following maintenance plan is defined:</p>

<h3>Phase 1 – Corrective maintenance</h3>
<ul>
  <li>Fix the FindBugs UR_UNINIT_READ issue in <code>Venue</code>.</li>
</ul>

<h3>Phase 2 – Preventive maintenance</h3>
<ul>
  <li>Introduce named packages.</li>
  <li>Add curly braces to all conditional statements.</li>
</ul>

<h3>Phase 3 – Perfective maintenance</h3>
<ul>
  <li>Remove unused imports.</li>
  <li>Improve variable naming and immutability where appropriate.</li>
</ul>

<p><strong>Possible conflicts:</strong></p>
<ul>
  <li>Package restructuring may conflict with parallel code changes and should be executed before other refactoring tasks.</li>
</ul>

<hr/>

<h2>7. Approval and schedule</h2>

<p>The proposed maintenance plan has been reviewed and approved.</p>
<p><strong>Approval date:</strong> DD/MM/YYYY</p>

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse:collapse; width:100%;">
  <thead>
    <tr>
      <th>Phase</th>
      <th>Start date</th>
      <th>End date</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Phase 1</td>
      <td>DD/MM/YYYY</td>
      <td>DD/MM/YYYY</td>
    </tr>
    <tr>
      <td>Phase 2</td>
      <td>DD/MM/YYYY</td>
      <td>DD/MM/YYYY</td>
    </tr>
    <tr>
      <td>Phase 3</td>
      <td>DD/MM/YYYY</td>
      <td>DD/MM/YYYY</td>
    </tr>
  </tbody>
</table>

<hr/>

<h2>8. Conclusion</h2>

<p>
  This diagnostic report identifies critical correctness and maintainability issues within the project.
  By applying the proposed maintenance plan, the overall software quality, reliability, and maintainability are expected to improve.
</p>

<p>
  A follow-up analysis will be performed after implementing the approved changes to compare the initial and final system states.
</p>

