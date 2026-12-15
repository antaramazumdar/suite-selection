# 09 — VISUAL: Suite Rankings Page (2027–2028 Room Selection)

**Upload to Project knowledge**, next to files 02–07. This file tells the assistant how to build the **Suite rankings** page from data already used in this kit. No new spreadsheet is needed beyond the P3-02 status roster that staff keep anyway.

The page shows where each 7-person and 8-person suite configuration stands during the confirmation window. It is a **draft for staff review**: the assistant builds it, and staff decide whether and with whom to share it.

---

## 1. Where the data comes from

The page uses only data this kit already defines:

| Data | Source in the kit | Column(s) |
|---|---|---|
| Which configurations exist, their group name, room type and members | The configuration columns shared by **L02**, **L06** and the Power Automate log (`Configurations_log_table_headers.csv`) | `configuration_id`, `group_name`, `room_type`, one row per member |
| Each configuration's status | **P3-02** required input: "status values must come from staff" | `status` (`confirmed` / `pending` / `void`) |
| Each configuration's rank | **P3-02** required input: ranks are "calculated by staff" (also what goes in **L04** `new_rank`) | `rank` |
| The rank at the previous update | The `rank` column of the previous P3-02 roster | `previous_rank` |
| How many suites of each type are available | **07_DECISIONS_LOG.md**, section 2, rows "Suites available — 8-person" and "Suites available — 7-person" (see section 9) | — |
| When the ranks were updated | The export time of the roster (staff say it, or it's in the file name) | — |

### The P3-02 configuration status roster (layout S01)

This is the file staff upload at P3-02. It is **not a mail-merge layout**: it is staff-only and holds names. Columns, in order:

```
email,first_name,last_name,student_id,configuration_id,group_name,room_type,member_names,status,rank,previous_rank,notes_for_staff
```

- The first 8 columns are the L06 columns, filled the same way (copy them from the Power Automate log or the L02/L06 files).
- `status`, `rank`, `previous_rank` are **staff-supplied** and must be the same on every row of one configuration.
- `rank` is blank for void configurations. `previous_rank` is blank for a configuration that had no rank at the last update.
- One row per member, like L02 and L06.

The header file is `csv_headers/S01_configuration_status_roster.csv`.

## 2. Hard rules (these add to the Project Instructions)

1. **No student names, emails or student IDs on the page.** The page shows only `group_name`, `configuration_id` and the member count. The page's data block holds only the columns in section 5.
2. **No void reasons.** A void configuration shows only "Void". Never show `accepting_member_name` (L05), `notes_for_staff`, or who confirmed elsewhere.
3. **No private information** (Project Instructions, rule 9).
4. **Never calculate a rank.** `rank`, `previous_rank` and `status` are copied exactly from staff files (rule 7). Allowed: counting members per configuration, copying the previous roster's `rank` into `previous_rank` by matching `configuration_id`, and the page's own display arithmetic (the ▲/▼ arrow and the suite line).
5. **The suite line is a display, not a decision.** It is drawn after the Nth active configuration, where N = suites available. Whether being above the line means getting a suite is a ResLife rule ([OPEN-E5], [MISSING PROCESS 3.5]). Never describe it as a guarantee.
6. **Suites only.** The page shows configurations whose `room_type` contains "suite". Others are left out, and the page says how many.
7. **Use the template exactly** (section 8). Change only the two data blocks (section 5). If staff want design changes, draft them as "Proposed change to 09".
8. **Never send or publish the page.** Staff check it and decide who sees it ([OPEN-V1], section 9).

## 3. When to build it

- Step **P3-02V**: a staff member types "P3-02V" (or asks for "the rankings page") and uploads the current S01 roster, plus the previous one if they want movement arrows.
- At the end of a **P3-02** run, offer it in one line. Don't build it unprompted.

## 4. Checks before building (report, then wait for a go-ahead)

Report in chat, in the format of "Checking uploaded data" in the Project Instructions:

- File names, row counts, columns found and how they map to S01.
- Configurations by room type and status (count rows per `configuration_id` for member counts).
- A configuration whose rows disagree on `status`, `rank`, `group_name` or `room_type`.
- Two active configurations with the same `rank` in one room type; an active configuration with no `rank`; a void one that still has a `rank`.
- Any `status` other than confirmed / pending / void.
- Configurations with no `group_name` (the page would show the ID instead; ask whether that's fine).
- If a previous roster was uploaded: configurations that are new or have disappeared since then.
- **Staff-only, chat only:** students who appear in more than one active configuration ([MISSING PROCESS 2.8]). **This must never appear on the page.**
- Suites available: is each suite type filled in the Decisions Log? If not, stop and ask (HUMAN INPUT NEEDED).

Don't fix, drop or merge anything silently. Build only after staff confirm.

## 5. How to build it

1. Take the template in section 8. Change nothing except the two blocks below.
2. **Config block.** Replace the JSON inside `<script type="application/json" id="config">` with:
   ```json
   {"label":"<roster file name>","updated_at":"<export date and time>","suites_available":{"8-person suite":<n>,"7-person suite":<n>}}
   ```
   Use the exact `room_type` text from the roster as the keys and the numbers from the Decisions Log. Only the label "Sample data" makes the page say "made-up groups for testing".
3. **Data block.** Replace everything between `<script type="text/plain" id="sample">` and the next `</script>` with **one row per suite configuration** (not per member), with exactly these columns:
   ```
   configuration_id,group_name,room_type,member_count,status,rank,previous_rank
   ```
   - `member_count` = the number of S01 rows for that `configuration_id`.
   - `previous_rank` = the `rank` value copied from the previous roster for the same `configuration_id`, or as given in the current file, or blank.
   - All other values copied exactly.
4. Create the page as an HTML artifact titled **Suite rankings**.
5. Before handing it over, search the finished HTML for every first name, last name, email and student ID in the uploaded files. If any appears, remove it and say so.

The page can also read an S01 roster directly: staff can load the file in the page's "Load your own ranking file" panel, and the page ignores the name, email, ID and notes columns. Suite counts then come from the config block.

## 6. Output format

- Header line: **Step P3-02V — Suite rankings page | Cycle 2027–2028 | Draft for staff review**
- The check report (section 4) and the staff go-ahead.
- The artifact.
- **Human checkpoints:** a staff member compares three configurations (top, nearest the suite line, one void) against the roster; staff decide who may see the page ([OPEN-V1]); if students will see it, staff confirm group names don't identify anyone.
- **Open items:** [OPEN-E5], [OPEN-E6], [MISSING PROCESS 2.8], [MISSING PROCESS 3.5], [OPEN-V1] if not answered, and any problems from section 4.
- **Sources used:** 09 (this file), 03 step P3-02, 07 section 2 (suites available), and the uploaded file names.

## 7. What the page shows

- A tab for each suite type in the data.
- A summary line, for example "2 of 4 7-person suites confirmed · 2 held by pending groups · 2 groups beyond the available suites".
- One tile per available suite, filled in rank order (solid = confirmed, dashed = pending, empty = "No group yet"), with the configurations beyond the last suite listed under it.
- Key figures: suites available, groups ranked, confirmed, pending, void.
- The ranking ladder: rank, group name, configuration ID, member count, status, and movement since the last update. A line marks where the available suites run out. Warnings (no names) for duplicate ranks, missing ranks and rows that disagree.
- The void list: only "Void".
- Find a group: search by group name or configuration ID.
- A panel to load a newer S01 roster in the browser. Nothing loaded leaves the browser.

## 8. Template

Copy this page exactly. Change only the config block and the data block (section 5). The data shown is made up.

````html
<!DOCTYPE html>
<html lang="en"><head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Suite rankings</title>
<meta name="claude:search" content="A ranking board for 7-person and 8-person suite groups in a college room selection process. Each group sits on a ladder in rank order, by code name only, with its status (confirmed, pending or void) and how far its rank moved since the last update, and a line marks how many suites are available. Viewers can find a group by name or ID, or load a configuration status roster CSV. Similar to a waitlist board or leaderboard.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;600&family=Inter:wght@400;500;600&display=swap">
<style>
:root{color-scheme:light dark;--bg:light-dark(#dff1f7,#06222e);--ink:light-dark(#06222e,#dff1f7);--soft:light-dark(#bfe0ea,#0e3445);--card:light-dark(#ffffff,#0b2d3c);--mute:light-dark(#4a6470,#8fb3c0);--hot:#ff2e7e;--line:light-dark(#9cc7d4,#1d4a5c)}
:root[data-theme=light]{color-scheme:light}:root[data-theme=dark]{color-scheme:dark}
*{box-sizing:border-box;min-width:0}
html,body{margin:0}
body{background:var(--bg);color:var(--ink);font:16px/1.55 Inter,system-ui,sans-serif;overflow-x:clip}
h1,h2,.num{font-family:"Space Grotesk",Inter,sans-serif;font-weight:600}
.band{padding-block:clamp(24px,4vw,48px);padding-inline:max(5vw,16px);max-width:1240px;margin-inline:auto}
button,input{font:inherit;font-size:16px;color:inherit}
:focus-visible{outline:3px solid var(--hot);outline-offset:2px}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}
</style></head><body>

<style>
header h1{font-size:clamp(32px,6vw,52px);line-height:1.05;margin:0 0 8px}
.find{font-size:clamp(18px,2.4vw,22px);margin:0;max-width:60ch}
.small{font-size:13px;color:var(--mute)}
.tabs{display:flex;flex-wrap:wrap;gap:8px;margin-top:20px}
.tabs button{min-height:44px;padding:0 18px;border:2px solid var(--ink);border-radius:999px;background:transparent;cursor:pointer;font-weight:600}
.tabs button[aria-pressed=true]{background:var(--ink);color:var(--bg)}
</style>
<header class="band">
  <h1>Suite rankings</h1>
  <p class="find" id="finding"></p>
  <p class="small" id="meta"></p>
  <div class="tabs" id="tabs" role="group" aria-label="Room type"></div>
</header>

<style>
.strip{display:grid;grid-template-columns:repeat(auto-fill,minmax(150px,1fr));gap:10px}
.suite{border-radius:12px;padding:14px;min-height:112px;display:flex;flex-direction:column;justify-content:space-between}
.suite.conf{background:var(--ink);color:var(--bg)}
.suite.pend{border:2px dashed var(--ink)}
.suite.open{border:2px dashed var(--line);color:var(--mute)}
.suite .num{font-size:30px;line-height:1}
.suite b{font-weight:600}
.wait{display:flex;flex-wrap:wrap;gap:8px;align-items:center;margin-top:14px}
.wait span{padding:6px 12px;border-radius:999px;background:var(--soft);font-size:14px}
.figs{display:grid;grid-template-columns:repeat(auto-fit,minmax(110px,1fr));gap:10px;margin-top:22px}
.figs div{border-top:2px solid var(--ink);padding-top:6px}
.figs .num{font-size:32px;line-height:1.1;display:block}
</style>
<section class="band" aria-labelledby="h-suites" style="padding-top:0">
  <h2 id="h-suites" style="font-size:20px;margin:0 0 12px">Suites available, filled in rank order</h2>
  <div class="strip" id="strip"></div>
  <div class="wait" id="wait"></div>
  <div class="figs" id="figs"></div>
</section>

<style>
.bar{display:flex;flex-wrap:wrap;gap:10px;align-items:end;justify-content:space-between;margin-bottom:14px}
.bar label{display:block;font-size:13px;color:var(--mute)}
.bar input{min-height:44px;width:min(320px,100%);padding:0 12px;border:2px solid var(--line);border-radius:10px;background:var(--card)}
#hit{font-size:15px;margin:0 0 12px;min-height:1.5em}
.lad{list-style:none;margin:0;padding:0;display:grid;gap:8px}
.row{display:grid;grid-template-columns:64px minmax(0,1fr) auto;gap:14px;align-items:start;background:var(--card);border-radius:12px;padding:14px}
.row.below{opacity:.78}
.row.match{box-shadow:0 0 0 3px var(--hot)}
.row .num{font-size:34px;line-height:1}
.row h3{margin:0;font-size:18px}
.row .who{font-size:14px;color:var(--mute);margin:4px 0 0}
.who mark{background:var(--hot);color:#fff;border-radius:4px;padding:0 3px}
.side{text-align:right;display:grid;gap:6px;justify-items:end}
.pill{font-size:13px;font-weight:600;padding:3px 10px;border-radius:999px;border:2px solid var(--ink);white-space:nowrap}
.pill.confirmed{background:var(--ink);color:var(--bg)}
.mv{font-size:13px;font-weight:600;white-space:nowrap}
.mv.up{color:light-dark(#0a7a4a,#5fe0a3)}.mv.down{color:var(--hot)}
.flag{font-size:13px;color:var(--hot);margin:6px 0 0}
.cut{list-style:none;display:flex;align-items:center;gap:10px;color:var(--hot);font-weight:600;font-size:14px;padding:4px 0}
.cut::before,.cut::after{content:"";flex:1;border-top:2px solid var(--hot)}
.void{margin-top:28px}
.void .row{opacity:.7}

@media(max-width:560px){.row{grid-template-columns:44px minmax(0,1fr)}.side{grid-column:2;justify-items:start;text-align:left;grid-auto-flow:column;justify-content:start}.row .num{font-size:26px}}
</style>
<section class="band" aria-labelledby="h-lad" style="padding-top:0">
  <div class="bar">
    <h2 id="h-lad" style="font-size:20px;margin:0">Ranking ladder</h2>
    <div><label for="q">Find a group</label><input id="q" type="search" placeholder="Group name or ID" autocomplete="off"></div>
  </div>
  <p id="hit" aria-live="polite"></p>
  <ol class="lad" id="lad"></ol>
  <div class="void" id="voidbox"></div>
</section>

<style>
.data details{background:var(--card);border-radius:12px;padding:14px 16px}
.data summary{cursor:pointer;font-weight:600;min-height:44px;display:flex;align-items:center}
.data textarea{width:100%;min-height:180px;font:13px/1.45 ui-monospace,Menlo,monospace;padding:10px;border:2px solid var(--line);border-radius:10px;background:var(--bg);color:var(--ink)}
.btns{display:flex;flex-wrap:wrap;gap:8px;margin:10px 0}
.btns button,.btns label{min-height:44px;padding:0 16px;border-radius:10px;border:2px solid var(--ink);background:transparent;cursor:pointer;font-weight:600;display:inline-flex;align-items:center}
.btns .go{background:var(--ink);color:var(--bg)}
#err{color:var(--hot);font-size:14px;margin:0}
code{overflow-wrap:anywhere}
</style>
<section class="band data" style="padding-top:0">
  <details id="det">
    <summary>Load your own ranking file</summary>
    <p class="small" style="margin-top:0">Ranks, previous ranks and statuses come from ResLife staff. This page only draws what the file says; it never calculates a rank. Nothing you load leaves this browser, and suite counts come from the Decisions Log.</p>
    <p style="font-size:14px;margin:0 0 6px">Load the <b>P3-02 configuration status roster</b>: the configuration columns used in L02, L06 and the Power Automate log (one row per member), plus <code>status</code>, <code>rank</code> and <code>previous_rank</code>. Needed: <code>configuration_id, room_type, status, rank</code>. Also read if present: <code>group_name, previous_rank, member_count, suites_available, updated_at</code>. Status is <code>confirmed</code>, <code>pending</code> or <code>void</code>. Names, emails, student IDs and notes are ignored and never shown.</p>
    <div class="btns">
      <label for="file">Choose CSV file<input id="file" type="file" accept=".csv,text/csv" hidden></label>
      <button type="button" id="use" class="go">Use pasted text</button>
      <button type="button" id="copy">Copy built-in CSV</button>
      <button type="button" id="reset">Back to built-in data</button>
    </div>
    <p id="err" role="status"></p>
    <textarea id="paste" aria-label="Paste CSV text" spellcheck="false" placeholder="Paste the CSV text here, then press Use pasted text"></textarea>
  </details>
</section>

<script type="application/json" id="config">{"label":"Sample data","updated_at":"2027-03-30 17:00","suites_available":{"8-person suite":3,"7-person suite":4}}</script>
<script type="text/plain" id="sample">configuration_id,group_name,room_type,member_count,status,rank,previous_rank
1001,Castle Crew,8-person suite,8,confirmed,1,1
1007,Night Owls,8-person suite,8,confirmed,2,3
1012,The Octet,8-person suite,8,pending,3,4
1015,Third Floor,8-person suite,8,pending,4,5
1004,Bridge Club,8-person suite,8,void,,2
1002,Lakeside Seven,7-person suite,7,confirmed,1,1
1005,Maple Hall,7-person suite,7,confirmed,2,2
1009,Quiet Corner,7-person suite,7,pending,3,4
1011,Robotics Row,7-person suite,7,pending,4,5
1014,Sunroom,7-person suite,7,pending,5,6
1018,West Wing,7-person suite,7,pending,6,7
1006,Late Lunch,7-person suite,7,void,,3
</script>
<script>
{
const $=id=>document.getElementById(id);
let CFG={};try{CFG=JSON.parse($('config').textContent)}catch{CFG={}}
const SAMPLE=$('sample').textContent.trim();
const esc=s=>String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
let groups=[],types=[],cur='',src='',upd='',notes=[];

function parse(t){const out=[];let row=[],f='',q=false;for(let i=0;i<t.length;i++){const c=t[i];if(q){if(c=='"'){if(t[i+1]=='"'){f+='"';i++}else q=false}else f+=c}else if(c=='"')q=true;else if(c==','){row.push(f);f=''}else if(c=='\n'||c=='\r'){if(c=='\r'&&t[i+1]=='\n')i++;row.push(f);f='';if(row.some(x=>x.trim()!==''))out.push(row);row=[]}else f+=c}row.push(f);if(row.some(x=>x.trim()!==''))out.push(row);return out}

// Columns the page reads. Every other column (email, names, student_id, member_names, notes_for_staff, ...) is ignored and never stored.
const READ=['configuration_id','group_name','room_type','status','rank','previous_rank','member_count','suites_available','updated_at'];
const NEED=['configuration_id','room_type','status','rank'];
function load(text,label,updatedAt){
  const rows=parse(text.replace(/^﻿/,''));
  if(rows.length<2)throw new Error('The file has no data rows.');
  const h=rows[0].map(x=>x.trim().toLowerCase());
  const miss=NEED.filter(n=>!h.includes(n));
  if(miss.length)throw new Error('Missing columns: '+miss.join(', ')+'. Use the P3-02 configuration status roster (see 09 in Project knowledge).');
  const idx={};READ.forEach(k=>idx[k]=h.indexOf(k));
  const get=(r,k)=>idx[k]<0?'':(r[idx[k]]??'').trim();
  const by=new Map();const nt=[];
  rows.slice(1).forEach(r=>{const id=get(r,'configuration_id');if(!id)return;
    const o={id,name:get(r,'group_name'),type:get(r,'room_type'),status:get(r,'status').toLowerCase(),rank:get(r,'rank'),prev:get(r,'previous_rank'),mc:get(r,'member_count'),avail:get(r,'suites_available'),updated:get(r,'updated_at')};
    if(!by.has(id))by.set(id,{...o,rows:1,clash:false});else{const g=by.get(id);g.rows++;['type','status','rank','prev','name'].forEach(k=>{if(g[k]!==o[k])g.clash=true})}});
  const g=[...by.values()].map(x=>({id:x.id,name:x.name||x.id,type:x.type,status:x.status,
    rank:x.rank===''?null:+x.rank,prev:x.prev===''?null:+x.prev,size:x.mc!==''?x.mc:String(x.rows),
    avail:x.avail===''?null:+x.avail,updated:x.updated,clash:x.clash}));
  const bad=g.filter(x=>!['confirmed','pending','void'].includes(x.status));
  if(bad.length)throw new Error('Unknown status for configuration '+bad.map(x=>x.id).join(', ')+'. Use confirmed, pending or void.');
  const suites=g.filter(x=>/suite/i.test(x.type));
  if(!suites.length)throw new Error('No suite configurations in this file (room_type must contain "suite").');
  const other=g.length-suites.length;if(other)nt.push(`${other} non-suite configuration${other==1?'':'s'} left out`);
  groups=suites;notes=nt;types=[...new Set(suites.map(x=>x.type))];if(!types.includes(cur))cur=types[0];
  src=label;upd=updatedAt||[...new Set(suites.map(x=>x.updated).filter(Boolean))].join(', ');draw();
}
function availFor(t,list){const c=CFG.suites_available||{};const k=Object.keys(c).find(k=>k.toLowerCase()===t.toLowerCase());if(k!=null&&c[k]!==''&&c[k]!=null)return +c[k];return list.find(x=>x.avail!=null)?.avail??null}

function draw(){
  $('tabs').innerHTML=types.map(t=>`<button type="button" aria-pressed="${t===cur}" data-t="${esc(t)}">${esc(t)}</button>`).join('');
  const all=groups.filter(g=>g.type===cur);
  const live=all.filter(g=>g.status!=='void').sort((a,b)=>(a.rank??1e9)-(b.rank??1e9));
  const voids=all.filter(g=>g.status==='void');
  const avail=availFor(cur,all);
  const conf=live.filter(g=>g.status==='confirmed').length,pend=live.length-conf;
  const n=avail??live.length,waiting=avail==null?0:Math.max(0,live.length-avail);
  const dupRank=new Set(live.map(g=>g.rank).filter((r,i,a)=>r!=null&&a.indexOf(r)!==i));

  $('finding').textContent=avail==null?`${live.length} ${cur} groups ranked; the number of suites available isn't set.`
    :`${conf} of ${avail} ${cur}s confirmed · ${Math.max(0,Math.min(avail,live.length)-conf)} held by pending groups · ${waiting} group${waiting==1?'':'s'} beyond the available suites`;
  $('meta').textContent=[src+(src==='Sample data'?' (made-up groups for testing)':''),'updated '+(upd||'not stated'),'ranks supplied by ResLife staff, not calculated here',...notes].join(' · ');

  const tiles=[];for(let i=0;i<n;i++){const g=live[i];
    tiles.push(g?`<div class="suite ${g.status==='confirmed'?'conf':'pend'}"><span class="num">${i+1}</span><span><b>${esc(g.name)}</b><br><span style="font-size:13px">${g.status==='confirmed'?'Confirmed':'Pending'}</span></span></div>`
      :`<div class="suite open"><span class="num">${i+1}</span><span>No group yet</span></div>`)}
  $('strip').innerHTML=tiles.join('');
  $('wait').innerHTML=avail==null||!waiting?'':'<span style="background:none;padding-left:0">Beyond the available suites:</span>'+live.slice(avail).map(g=>`<span>${esc(g.rank??'?')}. ${esc(g.name)}</span>`).join('');
  const F=[[avail??'—','Suites available'],[live.length,'Groups ranked'],[conf,'Confirmed'],[pend,'Pending'],[voids.length,'Void']];
  $('figs').innerHTML=F.map(([v,l])=>`<div><span class="num">${esc(v)}</span><span class="small">${l}</span></div>`).join('');

  const q=$('q').value.trim().toLowerCase();
  const card=(g,below)=>{
    const d=g.prev!=null&&g.rank!=null?g.prev-g.rank:null;
    const mv=g.status==='void'?'':d==null?'<span class="mv">New</span>':d>0?`<span class="mv up">▲ ${d} (was ${g.prev})</span>`:d<0?`<span class="mv down">▼ ${-d} (was ${g.prev})</span>`:'<span class="mv" style="color:var(--mute)">No change</span>';
    const flags=[];
    if(g.clash)flags.push('Rows for this configuration disagree (rank, status, name or room type): check the file');
    if(g.status!=='void'&&dupRank.has(g.rank))flags.push('Another group has the same rank');
    if(g.status!=='void'&&g.rank==null)flags.push('No rank in the file');
    const match=q&&(g.name+' '+g.id).toLowerCase().includes(q);
    return `<li class="row${below?' below':''}${match?' match':''}"><span class="num">${g.status==='void'?'—':esc(g.rank??'?')}</span>
      <div><h3>${esc(g.name)} <span class="small">${esc(g.id)}${g.size?' · '+esc(g.size)+' members':''}</span></h3>${flags.map(f=>`<p class="flag">${f}</p>`).join('')}</div>
      <div class="side"><span class="pill ${g.status}">${g.status[0].toUpperCase()+g.status.slice(1)}</span>${mv}</div></li>`};
  const items=[];live.forEach((g,i)=>{if(avail!=null&&i===avail)items.push(`<li class="cut">${avail} suite${avail==1?'':'s'} available above this line</li>`);items.push(card(g,avail!=null&&i>=avail))});
  if(avail!=null&&live.length<=avail&&live.length)items.push(`<li class="cut">${avail} suites available · ${avail-live.length} not yet taken</li>`);
  $('lad').innerHTML=items.join('')||'<li class="small">No active groups for this room type.</li>';
  $('voidbox').innerHTML=voids.length?`<h2 style="font-size:18px;margin:0 0 10px">No longer active (void)</h2><ol class="lad">${voids.map(g=>card(g)).join('')}</ol>`:'';
  if(!q){$('hit').textContent='';return}
  const hits=groups.filter(g=>(g.name+' '+g.id).toLowerCase().includes(q));
  $('hit').textContent=hits.length?hits.map(g=>`${g.type}: ${g.name} (${g.status==='void'?'void':'rank '+(g.rank??'?')+', '+g.status})`).join(' · '):'No group matches that name or ID.';
}

const ok=m=>{$('err').textContent=m},fail=x=>{$('err').textContent=x.message};
$('tabs').addEventListener('click',e=>{const b=e.target.closest('button');if(b){cur=b.dataset.t;draw()}});
$('q').addEventListener('input',draw);
$('file').addEventListener('change',async e=>{const f=e.target.files[0];if(!f)return;try{load(await f.text(),f.name,'');ok('Loaded '+f.name+'. Names and emails in the file were ignored.')}catch(x){fail(x)}e.target.value=''});
$('use').addEventListener('click',()=>{try{load($('paste').value,'Pasted data','');$('paste').value='';ok('Loaded pasted data. Names and emails were ignored, and the text box was cleared.')}catch(x){fail(x)}});
$('reset').addEventListener('click',()=>{load(SAMPLE,CFG.label||'Built-in data',CFG.updated_at);ok('Back to the built-in data.')});
$('copy').addEventListener('click',async()=>{try{await navigator.clipboard.writeText(SAMPLE);ok('Built-in CSV copied.')}catch{ok('Copy was blocked by the browser.')}});
load(SAMPLE,CFG.label||'Built-in data',CFG.updated_at);
}
</script>
</body></html>````

## 9. Lines to add to the other kit files

**01_PROJECT_INSTRUCTIONS.md**, under "Output format", add:

> - Visual pages: build only the pages described in Project knowledge files whose names start with `09_`, using their templates exactly. Visual pages are drafts for staff review and never show student names, emails, student IDs or private information.

**03_RUNBOOK.md**:

- In the step index, add: `| P3-02V | Suite rankings page | 3 | — |`
- In **P3-02 → Required inputs**, replace the first bullet with: "Current configuration status roster in layout **S01** (09_ARTIFACT_SUITE_RANKINGS.md, section 1). Status and rank values must come from staff."
- In **P3-02 → Assistant outputs**, add: "Offer the Suite rankings page (P3-02V) in one line."
- Add the step:

> ## P3-02V — Suite rankings page
> **Source:** 09_ARTIFACT_SUITE_RANKINGS.md.
> **Required inputs:** the current S01 roster; optionally the previous S01 roster (for movement arrows); suites available per suite type in the Decisions Log.
> **Assistant outputs:** the check report, then (after a go-ahead) the Suite rankings page built from the 09 template.
> **Blocking items:** suites available blank in the Decisions Log; [OPEN-V1] before anyone outside ResLife staff sees it.
> **Privacy:** the page never shows names, emails, student IDs or void reasons.
> **Human checkpoints:** staff check three configurations against the roster and decide who sees the page.

**05_MAIL_MERGE_CSV_LAYOUTS.md**, after "Not a mail-merge layout: the Power Automate log", add:

> ### Not a mail-merge layout: S01 configuration status roster
> `email,first_name,last_name,student_id,configuration_id,group_name,room_type,member_names,status,rank,previous_rank,notes_for_staff`
> The P3-02 input (09_ARTIFACT_SUITE_RANKINGS.md, section 1). Staff-only. `status`, `rank` and `previous_rank` come from staff and are the same on every row of a configuration. Never use it as a merge source.

**06_OPEN_QUESTIONS.md**, section B, add:

> | OPEN-V1 | Who may see the Suite rankings page: ResLife staff only, or students too? If students, how is it shared, and do group names need approval? | P3-02V |

**07_DECISIONS_LOG.md**, section 2, add two rows (numbers come from the approved inventory, P1-01):

> | Suites available — 8-person suite | |
> | Suites available — 7-person suite | |

**csv_headers/**: add `S01_configuration_status_roster.csv` with the S01 header row.
