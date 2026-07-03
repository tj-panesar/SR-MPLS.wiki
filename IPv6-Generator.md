<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>IPv4 and IPv6 Dual Stack Generator</title>
  <style>
    :root {
      --bg: #f5f7fb;
      --card: #ffffff;
      --ink: #172033;
      --muted: #667085;
      --blue: #1d4ed8;
      --blue-dark: #1e3a8a;
      --cyan: #0891b2;
      --green: #059669;
      --orange: #ea580c;
      --purple: #7c3aed;
      --border: #d9e2ef;
      --soft-blue: #eef6ff;
      --soft-green: #ecfdf5;
      --soft-purple: #f5f3ff;
      --soft-orange: #fff7ed;
      --shadow: 0 18px 45px rgba(15, 23, 42, 0.08);
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      color: var(--ink);
      background:
        radial-gradient(circle at top left, rgba(29, 78, 216, 0.12), transparent 34%),
        radial-gradient(circle at top right, rgba(124, 58, 237, 0.11), transparent 32%),
        var(--bg);
    }

    .page {
      max-width: 1280px;
      margin: 0 auto;
      padding: 28px;
    }

    header {
      display: grid;
      grid-template-columns: 1.25fr 0.75fr;
      gap: 22px;
      align-items: stretch;
      margin-bottom: 22px;
    }

    .hero, .panel, .result-card, .reference-card {
      background: rgba(255, 255, 255, 0.92);
      border: 1px solid var(--border);
      border-radius: 24px;
      box-shadow: var(--shadow);
    }

    .hero {
      padding: 28px;
      position: relative;
      overflow: hidden;
    }

    .hero::after {
      content: "";
      position: absolute;
      right: -70px;
      top: -70px;
      width: 210px;
      height: 210px;
      border-radius: 999px;
      background: linear-gradient(135deg, rgba(29, 78, 216, 0.16), rgba(124, 58, 237, 0.14));
    }

    h1 {
      font-size: clamp(34px, 4vw, 56px);
      line-height: 0.95;
      margin: 0 0 14px;
      letter-spacing: -0.045em;
      color: var(--blue-dark);
    }

    .subtitle {
      font-size: 18px;
      color: var(--muted);
      max-width: 760px;
      margin: 0 0 18px;
    }

    .byline {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      padding: 9px 14px;
      border-radius: 999px;
      background: var(--soft-blue);
      color: var(--blue-dark);
      font-weight: 700;
      font-size: 14px;
    }

    .summary {
      padding: 24px;
      display: flex;
      flex-direction: column;
      justify-content: center;
      gap: 14px;
    }

    .summary-icon {
      width: 58px;
      height: 58px;
      border-radius: 18px;
      display: grid;
      place-items: center;
      color: white;
      background: linear-gradient(135deg, var(--blue), var(--purple));
      font-size: 28px;
      font-weight: 900;
    }

    .summary p { margin: 0; color: var(--muted); line-height: 1.55; }

    .tags {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .tag {
      padding: 7px 10px;
      border-radius: 999px;
      background: #f1f5f9;
      color: #334155;
      font-size: 12px;
      font-weight: 700;
    }

    .grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 22px;
      margin-bottom: 22px;
    }

    .panel {
      padding: 22px;
    }

    .panel-title {
      display: flex;
      justify-content: space-between;
      align-items: start;
      gap: 14px;
      margin-bottom: 18px;
    }

    h2 {
      margin: 0;
      color: var(--blue-dark);
      font-size: 24px;
      letter-spacing: -0.025em;
    }

    .hint {
      color: var(--muted);
      font-size: 13px;
      line-height: 1.45;
      max-width: 620px;
      margin: 4px 0 0;
    }

    label {
      display: block;
      font-size: 13px;
      color: #344054;
      font-weight: 800;
      margin-bottom: 7px;
    }

    input, select, textarea {
      width: 100%;
      padding: 12px 13px;
      border: 1px solid #cbd5e1;
      border-radius: 14px;
      font: inherit;
      color: var(--ink);
      outline: none;
      background: #fff;
      transition: border-color .2s, box-shadow .2s;
    }

    input:focus, select:focus, textarea:focus {
      border-color: var(--blue);
      box-shadow: 0 0 0 4px rgba(29, 78, 216, 0.12);
    }

    .form-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 15px;
    }

    .form-grid.three {
      grid-template-columns: repeat(3, minmax(0, 1fr));
    }

    .span-2 { grid-column: span 2; }
    .span-3 { grid-column: span 3; }

    .button-row {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-top: 18px;
    }

    button {
      border: 0;
      border-radius: 14px;
      padding: 12px 16px;
      font-weight: 900;
      cursor: pointer;
      color: #fff;
      background: linear-gradient(135deg, var(--blue), var(--purple));
      box-shadow: 0 10px 24px rgba(29, 78, 216, 0.18);
    }

    button.secondary {
      background: #0f172a;
    }

    button.ghost {
      color: var(--blue-dark);
      background: var(--soft-blue);
      box-shadow: none;
    }

    .results {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 14px;
      margin-top: 18px;
    }

    .result-card {
      box-shadow: none;
      padding: 16px;
      border-radius: 18px;
      overflow-wrap: anywhere;
    }

    .result-card h3 {
      margin: 0 0 7px;
      font-size: 14px;
      color: var(--muted);
      text-transform: uppercase;
      letter-spacing: .05em;
    }

    .result-card .value {
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", monospace;
      font-size: 15px;
      line-height: 1.45;
      font-weight: 800;
      color: #111827;
      white-space: pre-wrap;
    }

    .good { border-left: 5px solid var(--green); background: var(--soft-green); }
    .blue { border-left: 5px solid var(--blue); background: var(--soft-blue); }
    .purple { border-left: 5px solid var(--purple); background: var(--soft-purple); }
    .orange { border-left: 5px solid var(--orange); background: var(--soft-orange); }

    .alert {
      margin-top: 14px;
      padding: 12px 14px;
      border-radius: 14px;
      background: #fff1f2;
      color: #9f1239;
      border: 1px solid #fecdd3;
      display: none;
      font-weight: 700;
      line-height: 1.45;
    }

    .reference-grid {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 14px;
      margin-bottom: 24px;
    }

    .reference-card {
      padding: 18px;
      box-shadow: none;
      min-height: 150px;
    }

    .reference-card h3 {
      margin: 0 0 10px;
      color: var(--blue-dark);
      font-size: 17px;
    }

    .reference-card p, .reference-card li {
      color: var(--muted);
      font-size: 13px;
      line-height: 1.5;
    }

    ul { padding-left: 18px; margin: 8px 0 0; }

    .footer {
      color: var(--muted);
      text-align: center;
      font-size: 13px;
      padding: 10px 0 4px;
    }

    @media (max-width: 980px) {
      header, .grid { grid-template-columns: 1fr; }
      .reference-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
      .form-grid, .form-grid.three, .results { grid-template-columns: 1fr; }
      .span-2, .span-3 { grid-column: span 1; }
    }

    @media (max-width: 560px) {
      .page { padding: 16px; }
      .reference-grid { grid-template-columns: 1fr; }
      .panel, .hero, .summary { padding: 18px; }
    }
  </style>
</head>
<body>
  <main class="page">
    <header>
      <section class="hero">
        <h1>IPv4 + IPv6 Dual Stack Generator</h1>
        <p class="subtitle">A single-page tool for planning IPv4 and IPv6 addressing, creating IPv4-embedded IPv6 prefixes, calculating subnet ranges, and validating dual-stack design inputs.</p>
        <div class="byline">Designed by TJ Panesar</div>
      </section>
      <aside class="summary">
        <div class="summary-icon">IP</div>
        <p><strong>Dual stack</strong> means IPv4 and IPv6 operate side-by-side. This page helps generate paired addressing, calculate subnets, and build IPv4-embedded IPv6 mappings for lab, enterprise, and service-provider designs.</p>
        <div class="tags">
          <span class="tag">IPv4 CIDR</span>
          <span class="tag">IPv6 Prefix</span>
          <span class="tag">Dual Stack</span>
          <span class="tag">Subnet Calculator</span>
          <span class="tag">IPv4 Embedded IPv6</span>
        </div>
      </aside>
    </header>

    <section class="grid">
      <div class="panel">
        <div class="panel-title">
          <div>
            <h2>1. Dual Stack Address Generator</h2>
            <p class="hint">Enter an IPv4 network and an IPv6 prefix. The tool creates a matching IPv4 subnet summary, IPv6 prefix summary, and an IPv4-embedded IPv6 prefix using the last 32 bits of the IPv6 address.</p>
          </div>
        </div>

        <div class="form-grid">
          <div>
            <label for="dual-ipv4">IPv4 Network</label>
            <input id="dual-ipv4" value="10.10.10.0" placeholder="10.10.10.0" />
          </div>
          <div>
            <label for="dual-ipv4-prefix">IPv4 Prefix</label>
            <input id="dual-ipv4-prefix" type="number" min="0" max="32" value="28" />
          </div>
          <div>
            <label for="dual-ipv6">IPv6 Base Prefix</label>
            <input id="dual-ipv6" value="2001:db8:85a3::" placeholder="2001:db8:85a3::" />
          </div>
          <div>
            <label for="dual-ipv6-prefix">IPv6 Base Prefix Length</label>
            <input id="dual-ipv6-prefix" type="number" min="0" max="128" value="96" />
          </div>
        </div>

        <div class="button-row">
          <button onclick="generateDualStack()">Generate Dual Stack</button>
          <button class="ghost" onclick="loadExample()">Load Example</button>
        </div>
        <div id="dual-alert" class="alert"></div>
        <div id="dual-results" class="results"></div>
      </div>

      <div class="panel">
        <div class="panel-title">
          <div>
            <h2>2. IPv4 Calculator</h2>
            <p class="hint">Calculate network address, broadcast address, usable host range, wildcard mask, subnet mask, and total address count from an IPv4 CIDR.</p>
          </div>
        </div>

        <div class="form-grid">
          <div>
            <label for="ipv4-address">IPv4 Address</label>
            <input id="ipv4-address" value="192.168.100.25" placeholder="192.168.100.25" />
          </div>
          <div>
            <label for="ipv4-prefix">Prefix Length</label>
            <input id="ipv4-prefix" type="number" min="0" max="32" value="24" />
          </div>
        </div>
        <div class="button-row">
          <button onclick="calculateIPv4()">Calculate IPv4</button>
        </div>
        <div id="ipv4-alert" class="alert"></div>
        <div id="ipv4-results" class="results"></div>
      </div>
    </section>

    <section class="grid">
      <div class="panel">
        <div class="panel-title">
          <div>
            <h2>3. IPv6 Calculator</h2>
            <p class="hint">Calculate IPv6 prefix network, start address, end address, total addresses, subnet size, and standard compressed representation.</p>
          </div>
        </div>

        <div class="form-grid">
          <div>
            <label for="ipv6-address">IPv6 Address</label>
            <input id="ipv6-address" value="2001:db8:85a3::10.10.10.5" placeholder="2001:db8:85a3::1" />
          </div>
          <div>
            <label for="ipv6-prefix">Prefix Length</label>
            <input id="ipv6-prefix" type="number" min="0" max="128" value="124" />
          </div>
        </div>
        <div class="button-row">
          <button onclick="calculateIPv6()">Calculate IPv6</button>
        </div>
        <div id="ipv6-alert" class="alert"></div>
        <div id="ipv6-results" class="results"></div>
      </div>

      <div class="panel">
        <div class="panel-title">
          <div>
            <h2>4. IPv4 to IPv6 Embedded Converter</h2>
            <p class="hint">Embed an IPv4 address or subnet into an IPv6 prefix. This is useful for documentation, transition examples, lab testing, and deterministic mapping.</p>
          </div>
        </div>

        <div class="form-grid">
          <div>
            <label for="embed-prefix">IPv6 /96 Prefix</label>
            <input id="embed-prefix" value="2001:db8:85a3::" placeholder="2001:db8:85a3::" />
          </div>
          <div>
            <label for="embed-ipv4">IPv4 Address</label>
            <input id="embed-ipv4" value="10.10.10.0" placeholder="10.10.10.0" />
          </div>
          <div>
            <label for="embed-ipv4-prefix">IPv4 Prefix</label>
            <input id="embed-ipv4-prefix" type="number" min="0" max="32" value="28" />
          </div>
          <div>
            <label for="embed-mode">Output Format</label>
            <select id="embed-mode">
              <option value="mixed">Mixed IPv6 + dotted IPv4</option>
              <option value="hex">Full hexadecimal IPv6</option>
            </select>
          </div>
        </div>
        <div class="button-row">
          <button onclick="convertEmbedded()">Convert</button>
        </div>
        <div id="embed-alert" class="alert"></div>
        <div id="embed-results" class="results"></div>
      </div>
    </section>

    <section class="reference-grid">
      <div class="reference-card blue">
        <h3>Dual Stack Rule</h3>
        <p>IPv4 and IPv6 run independently on the same interface, host, or service. A dual-stack interface usually has one IPv4 address and one or more IPv6 addresses.</p>
      </div>
      <div class="reference-card purple">
        <h3>IPv4-Embedded IPv6</h3>
        <p>For IPv4-embedded notation, the IPv4 value occupies the final 32 bits of the IPv6 address. A common base is an IPv6 /96 prefix.</p>
      </div>
      <div class="reference-card orange">
        <h3>Prefix Conversion</h3>
        <p>If embedding an IPv4 subnet into a /96 IPv6 prefix, the IPv6 prefix length is calculated as 96 + IPv4 prefix length.</p>
        <p><strong>Example:</strong> IPv4 /28 becomes IPv6 /124.</p>
      </div>
      <div class="reference-card good">
        <h3>Design Tip</h3>
        <p>Use documentation prefixes such as 2001:db8::/32 in examples. In production, use your assigned IPv6 global unicast prefix.</p>
      </div>
    </section>

    <div class="footer">IPv4 and IPv6 Dual Stack Generator • Calculator • IPv4-Embedded IPv6 Mapper</div>
  </main>

  <script>
    const $ = (id) => document.getElementById(id);

    function showAlert(id, message) {
      const box = $(id);
      box.textContent = message;
      box.style.display = 'block';
    }

    function clearAlert(id) {
      const box = $(id);
      box.textContent = '';
      box.style.display = 'none';
    }

    function escapeHtml(value) {
      return String(value)
        .replaceAll('&', '&amp;')
        .replaceAll('<', '&lt;')
        .replaceAll('>', '&gt;')
        .replaceAll('"', '&quot;')
        .replaceAll("'", '&#039;');
    }

    function card(title, value, cls = 'blue') {
      return `<div class="result-card ${cls}"><h3>${escapeHtml(title)}</h3><div class="value">${escapeHtml(value)}</div></div>`;
    }

    function parsePrefix(value, min, max, label) {
      const n = Number(value);
      if (!Number.isInteger(n) || n < min || n > max) {
        throw new Error(`${label} must be an integer from ${min} to ${max}.`);
      }
      return n;
    }

    function parseIPv4(ip) {
      const parts = String(ip).trim().split('.');
      if (parts.length !== 4) throw new Error('Invalid IPv4 address. Use dotted decimal format such as 10.10.10.1.');
      let n = 0;
      for (const part of parts) {
        if (!/^[0-9]+$/.test(part)) throw new Error('Invalid IPv4 address. Octets must be decimal numbers.');
        const octet = Number(part);
        if (octet < 0 || octet > 255) throw new Error('Invalid IPv4 address. Each octet must be between 0 and 255.');
        n = ((n << 8) | octet) >>> 0;
      }
      return n >>> 0;
    }

    function ipv4ToString(n) {
      return [24, 16, 8, 0].map((shift) => (n >>> shift) & 255).join('.');
    }

    function ipv4ToHexPair(n) {
      const high = ((n >>> 16) & 0xffff).toString(16).padStart(4, '0');
      const low = (n & 0xffff).toString(16).padStart(4, '0');
      return `${high}:${low}`;
    }

    function ipv4Mask(prefix) {
      if (prefix === 0) return 0;
      return (0xffffffff << (32 - prefix)) >>> 0;
    }

    function calculateIPv4Core(ip, prefixValue) {
      const prefix = parsePrefix(prefixValue, 0, 32, 'IPv4 prefix');
      const ipNum = parseIPv4(ip);
      const mask = ipv4Mask(prefix);
      const wildcard = (~mask) >>> 0;
      const network = (ipNum & mask) >>> 0;
      const broadcast = (network | wildcard) >>> 0;
      const total = 2 ** (32 - prefix);
      let firstUsable = network;
      let lastUsable = broadcast;
      let usable = total;
      if (prefix <= 30) {
        firstUsable = network + 1;
        lastUsable = broadcast - 1;
        usable = total - 2;
      }
      return { prefix, ipNum, mask, wildcard, network, broadcast, total, usable, firstUsable, lastUsable };
    }

    function expandIPv6(ip) {
      ip = String(ip).trim().toLowerCase();
      if (!ip) throw new Error('Invalid IPv6 address.');
      if (ip.includes('.')) {
        const lastColon = ip.lastIndexOf(':');
        if (lastColon === -1) throw new Error('Invalid IPv4-embedded IPv6 address.');
        const ipv4Part = ip.slice(lastColon + 1);
        const ipv4Num = parseIPv4(ipv4Part);
        ip = ip.slice(0, lastColon + 1) + ipv4ToHexPair(ipv4Num);
      }
      if ((ip.match(/::/g) || []).length > 1) throw new Error('Invalid IPv6 address. Only one :: compression marker is allowed.');
      let parts;
      if (ip.includes('::')) {
        const [left, right] = ip.split('::');
        const leftParts = left ? left.split(':') : [];
        const rightParts = right ? right.split(':') : [];
        const missing = 8 - leftParts.length - rightParts.length;
        if (missing < 0) throw new Error('Invalid IPv6 address. Too many hextets.');
        parts = [...leftParts, ...Array(missing).fill('0'), ...rightParts];
      } else {
        parts = ip.split(':');
        if (parts.length !== 8) throw new Error('Invalid IPv6 address. Use 8 hextets or :: compression.');
      }
      if (parts.length !== 8) throw new Error('Invalid IPv6 address.');
      return parts.map((part) => {
        if (!/^[0-9a-f]{1,4}$/.test(part)) throw new Error(`Invalid IPv6 hextet: ${part}`);
        return BigInt(parseInt(part, 16));
      });
    }

    function ipv6PartsToBigInt(parts) {
      return parts.reduce((acc, part) => (acc << 16n) + part, 0n);
    }

    function bigIntToIPv6Parts(n) {
      const parts = [];
      for (let i = 7; i >= 0; i--) parts.push(Number((n >> BigInt(i * 16)) & 0xffffn));
      return parts;
    }

    function compressIPv6FromBigInt(n) {
      const parts = bigIntToIPv6Parts(n).map((x) => x.toString(16));
      let bestStart = -1, bestLen = 0, curStart = -1, curLen = 0;
      for (let i = 0; i <= 8; i++) {
        if (i < 8 && parts[i] === '0') {
          if (curStart === -1) curStart = i;
          curLen++;
        } else {
          if (curLen > bestLen) { bestStart = curStart; bestLen = curLen; }
          curStart = -1;
          curLen = 0;
        }
      }
      if (bestLen < 2) return parts.join(':');
      const before = parts.slice(0, bestStart).join(':');
      const after = parts.slice(bestStart + bestLen).join(':');
      if (!before && !after) return '::';
      if (!before) return `::${after}`;
      if (!after) return `${before}::`;
      return `${before}::${after}`;
    }

    function ipv6Mask(prefix) {
      if (prefix === 0) return 0n;
      return ((1n << BigInt(prefix)) - 1n) << BigInt(128 - prefix);
    }

    function calculateIPv6Core(ip, prefixValue) {
      const prefix = parsePrefix(prefixValue, 0, 128, 'IPv6 prefix');
      const ipBig = ipv6PartsToBigInt(expandIPv6(ip));
      const mask = ipv6Mask(prefix);
      const network = ipBig & mask;
      const hostBits = 128 - prefix;
      const size = 1n << BigInt(hostBits);
      const end = network + size - 1n;
      return { prefix, ipBig, network, end, size, hostBits };
    }

    function formatBigIntCount(n) {
      return n.toLocaleString('en-US');
    }

    function formatIPv4MappedMixed(baseNetwork96, ipv4Num, prefixLength) {
      const base = compressIPv6FromBigInt(baseNetwork96);
      const separator = base.endsWith('::') ? '' : ':';
      return `${base}${separator}${ipv4ToString(ipv4Num)}/${prefixLength}`;
    }

    function embeddedPrefix(prefix, ipv4, ipv4PrefixValue) {
      const ipv4Prefix = parsePrefix(ipv4PrefixValue, 0, 32, 'IPv4 prefix');
      const baseBig = ipv6PartsToBigInt(expandIPv6(prefix));
      const baseNetwork96 = baseBig & ipv6Mask(96);
      const ipv4Num = parseIPv4(ipv4);
      const embedded = baseNetwork96 + BigInt(ipv4Num);
      const newPrefix = 96 + ipv4Prefix;
      return { ipv4Prefix, baseNetwork96, embedded, newPrefix, mixed: formatIPv4MappedMixed(baseNetwork96, ipv4Num, newPrefix), hex: `${compressIPv6FromBigInt(embedded)}/${newPrefix}` };
    }

    function calculateIPv4() {
      clearAlert('ipv4-alert');
      const out = $('ipv4-results');
      out.innerHTML = '';
      try {
        const r = calculateIPv4Core($('ipv4-address').value, $('ipv4-prefix').value);
        out.innerHTML = [
          card('Network', `${ipv4ToString(r.network)}/${r.prefix}`, 'blue'),
          card('Broadcast', ipv4ToString(r.broadcast), 'purple'),
          card('Subnet Mask', ipv4ToString(r.mask), 'good'),
          card('Wildcard Mask', ipv4ToString(r.wildcard), 'orange'),
          card('Usable Range', `${ipv4ToString(r.firstUsable)} - ${ipv4ToString(r.lastUsable)}`, 'blue'),
          card('Total / Usable', `${r.total.toLocaleString()} total\n${r.usable.toLocaleString()} usable`, 'purple')
        ].join('');
      } catch (error) { showAlert('ipv4-alert', error.message); }
    }

    function calculateIPv6() {
      clearAlert('ipv6-alert');
      const out = $('ipv6-results');
      out.innerHTML = '';
      try {
        const r = calculateIPv6Core($('ipv6-address').value, $('ipv6-prefix').value);
        out.innerHTML = [
          card('Network Prefix', `${compressIPv6FromBigInt(r.network)}/${r.prefix}`, 'blue'),
          card('First Address', compressIPv6FromBigInt(r.network), 'good'),
          card('Last Address', compressIPv6FromBigInt(r.end), 'purple'),
          card('Host Bits', `${r.hostBits} host bits`, 'orange'),
          card('Total Addresses', formatBigIntCount(r.size), 'blue'),
          card('Compressed Input', compressIPv6FromBigInt(r.ipBig), 'purple')
        ].join('');
      } catch (error) { showAlert('ipv6-alert', error.message); }
    }

    function convertEmbedded() {
      clearAlert('embed-alert');
      const out = $('embed-results');
      out.innerHTML = '';
      try {
        const r = embeddedPrefix($('embed-prefix').value, $('embed-ipv4').value, $('embed-ipv4-prefix').value);
        const mode = $('embed-mode').value;
        const calc4 = calculateIPv4Core($('embed-ipv4').value, r.ipv4Prefix);
        const firstEmbedded = r.baseNetwork96 + BigInt(calc4.network);
        const lastEmbedded = r.baseNetwork96 + BigInt(calc4.broadcast);
        out.innerHTML = [
          card('Embedded Prefix', mode === 'mixed' ? r.mixed : r.hex, 'blue'),
          card('IPv6 Prefix Length', `/96 + IPv4 /${r.ipv4Prefix} = /${r.newPrefix}`, 'orange'),
          card('IPv4 Range', `${ipv4ToString(calc4.network)} - ${ipv4ToString(calc4.broadcast)}`, 'good'),
          card('IPv6 Range', `${compressIPv6FromBigInt(firstEmbedded)}\nthrough\n${compressIPv6FromBigInt(lastEmbedded)}`, 'purple')
        ].join('');
      } catch (error) { showAlert('embed-alert', error.message); }
    }

    function generateDualStack() {
      clearAlert('dual-alert');
      const out = $('dual-results');
      out.innerHTML = '';
      try {
        const r4 = calculateIPv4Core($('dual-ipv4').value, $('dual-ipv4-prefix').value);
        const r6 = calculateIPv6Core($('dual-ipv6').value, $('dual-ipv6-prefix').value);
        const emb = embeddedPrefix($('dual-ipv6').value, ipv4ToString(r4.network), r4.prefix);
        out.innerHTML = [
          card('IPv4 Network', `${ipv4ToString(r4.network)}/${r4.prefix}\nUsable: ${ipv4ToString(r4.firstUsable)} - ${ipv4ToString(r4.lastUsable)}`, 'blue'),
          card('IPv6 Base Prefix', `${compressIPv6FromBigInt(r6.network)}/${r6.prefix}\nRange starts: ${compressIPv6FromBigInt(r6.network)}`, 'purple'),
          card('IPv4-Embedded IPv6', `${emb.mixed}\nHex: ${compressIPv6FromBigInt(emb.embedded)}/${emb.newPrefix}`, 'orange'),
          card('Design Notes', `Dual stack runs IPv4 ${ipv4ToString(r4.network)}/${r4.prefix} and IPv6 ${compressIPv6FromBigInt(r6.network)}/${r6.prefix} side-by-side.\nEmbedded mapping is optional and uses the final 32 bits.`, 'good')
        ].join('');
      } catch (error) { showAlert('dual-alert', error.message); }
    }

    function loadExample() {
      $('dual-ipv4').value = '10.10.10.0';
      $('dual-ipv4-prefix').value = '28';
      $('dual-ipv6').value = '2001:db8:85a3::';
      $('dual-ipv6-prefix').value = '96';
      generateDualStack();
    }

    window.generateDualStack = generateDualStack;
    window.calculateIPv4 = calculateIPv4;
    window.calculateIPv6 = calculateIPv6;
    window.convertEmbedded = convertEmbedded;
    window.loadExample = loadExample;

    document.addEventListener('DOMContentLoaded', () => {
      generateDualStack();
      calculateIPv4();
      calculateIPv6();
      convertEmbedded();
    });
  </script>
</body>
</html>
