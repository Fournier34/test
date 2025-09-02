# test
import React, { useEffect, useMemo, useRef, useState } from "react";
import { Download, Upload, Plus, Trash2, Settings2, RefreshCcw, Package, Factory, FileSpreadsheet, ChevronLeft, ChevronRight, Tag as TagIcon } from "lucide-react";

// Minimal UI components (TailwindCSS)
const Section = ({ title, children, right }) => (
  <div className="bg-white rounded-2xl shadow p-5 mb-6">
    <div className="flex items-center justify-between mb-4">
      <h2 className="text-xl font-semibold flex items-center gap-2">{title}</h2>
      <div>{right}</div>
    </div>
    {children}
  </div>
);

const Label = ({ children }) => <label className="text-sm text-gray-600">{children}</label>;

const Input = ({ className = "", ...props }) => (
  <input
    className={
      "w-full rounded-xl border border-gray-200 px-3 py-2 focus:outline-none focus:ring-2 focus:ring-gray-200 " +
      className
    }
    {...props}
  />
);

const Button = ({ variant = "default", className = "", children, ...props }) => {
  const base = "inline-flex items-center gap-2 rounded-xl px-3 py-2 text-sm font-medium transition shadow-sm";
  const variants = {
    default: "bg-black text-white hover:bg-gray-800",
    ghost: "bg-white border border-gray-200 hover:bg-gray-50",
    subtle: "bg-gray-100 text-gray-900 hover:bg-gray-200",
    danger: "bg-red-600 text-white hover:bg-red-500",
  };
  return (
    <button className={`${base} ${variants[variant]} ${className}`} {...props}>
      {children}
    </button>
  );
};

const Tag = ({ children }) => (
  <span className="inline-flex items-center text-xs px-2 py-1 rounded-full bg-gray-100 text-gray-700 border border-gray-200">
    {children}
  </span>
);

// --- Data helpers ---
const emptyRules = { conditionnement: "", origine: "", preparation: "", cuisson: "", decoupe: "" };
const STORAGE_KEY = "referencement_fournisseurs_v1";

function useLocalStorageState(key, initial) {
  const [state, setState] = useState(() => {
    try {
      const raw = localStorage.getItem(key);
      return raw ? JSON.parse(raw) : initial;
    } catch {
      return initial;
    }
  });
  useEffect(() => {
    try { localStorage.setItem(key, JSON.stringify(state)); } catch {}
  }, [key, state]);
  return [state, setState];
}

function csvEscape(val) {
  if (val == null) return "";
  const s = String(val);
  if (s.includes(";") || s.includes("\n") || s.includes('"')) return '"' + s.replaceAll('"', '""') + '"';
  return s;
}

function toCSV(rows) {
  const header = ["SKU","Libellé","Exception","Conditionnement","Origine","Préparation","Cuisson","Découpe"].join(";");
  const body = rows.map(r => [r.sku,r.libelle,r.exception?"Oui":"Non",r.conditionnement??"",r.origine??"",r.preparation??"",r.cuisson??"",r.decoupe??""].map(csvEscape).join(";")).join("\n");
  return header + "\n" + body;
}

function download(filename, text) {
  const el = document.createElement("a");
  el.setAttribute("href","data:text/csv;charset=utf-8," + encodeURIComponent(text));
  el.setAttribute("download", filename);
  el.style.display = "none"; document.body.appendChild(el); el.click(); document.body.removeChild(el);
}

function parseCSV(text) {
  const lines = text.split(/\r?\n/).filter(l=>l.trim().length>0);
  if (!lines.length) return [];
  const header = lines[0].split(";").map(h=>h.trim().toLowerCase());
  const idx = name => header.indexOf(name.toLowerCase());
  const rows = lines.slice(1).map(line => {
    const cells = []; let cur = ""; let inQ = false;
    for (let i=0;i<line.length;i++){
      const c = line[i];
      if (inQ){
        if (c==='"' && line[i+1]==='"'){ cur+='"'; i++; }
        else if (c==='"'){ inQ=false; }
        else cur+=c;
      } else {
        if (c==='"') inQ=true; else if (c===';'){ cells.push(cur); cur=''; } else cur+=c;
      }
    }
    cells.push(cur);
    const get = (name)=>{ const i = idx(name); return i>=0? (cells[i]??"") : ""; };
    return {
      id: crypto.randomUUID(),
      sku: get("sku"),
      libelle: get("libellé") || get("libelle"),
      exception: /oui|yes|true/i.test(get("exception")),
      conditionnement: get("conditionnement"),
      origine: get("origine"),
      preparation: get("préparation") || get("preparation"),
      cuisson: get("cuisson"),
      decoupe: get("découpe") || get("decoupe"),
    };
  });
  return rows;
}

export default function ReferencementFunnel(){
  const [step, setStep] = useState(1);
  const [fournisseur, setFournisseur] = useLocalStorageState(STORAGE_KEY+":fournisseur", { name:"", contact:"", email:""});
  const [defaults, setDefaults] = useLocalStorageState(STORAGE_KEY+":defaults", { ...emptyRules });
  const [rows, setRows] = useLocalStorageState(STORAGE_KEY+":rows", []);
  const [query, setQuery] = useState("");
  const fileInputRef = useRef(null);

  const effectiveRows = useMemo(()=> rows.map(r=> ({
    ...r,
    conditionnement: r.exception ? r.conditionnement : r.conditionnement || defaults.conditionnement,
    origine: r.exception ? r.origine : r.origine || defaults.origine,
    preparation: r.exception ? r.preparation : r.preparation || defaults.preparation,
    cuisson: r.exception ? r.cuisson : r.cuisson || defaults.cuisson,
    decoupe: r.exception ? r.decoupe : r.decoupe || defaults.decoupe,
  })), [rows, defaults]);

  const filtered = useMemo(()=>{
    const q = query.trim().toLowerCase();
    if (!q) return effectiveRows;
    return effectiveRows.filter(r=> r.sku.toLowerCase().includes(q) || (r.libelle||"").toLowerCase().includes(q) || (r.origine||"").toLowerCase().includes(q));
  }, [effectiveRows, query]);

  function addEmptyRow(){ setRows(rs=> [...rs, { id: crypto.randomUUID(), sku:"", libelle:"", exception:false }]); }
  function bulkAddFromTextarea(text){
    const lines = text.split(/\r?\n/).map(l=>l.trim()).filter(Boolean);
    const additions = lines.map(l=>{
      let sku=l, lib="";
      if (l.includes(";")){ const [a,b] = l.split(";"); sku=a.trim(); lib=(b||"").trim(); }
      else if (l.includes("|")){ const [a,b] = l.split("|"); sku=a.trim(); lib=(b||"").trim(); }
      return { id: crypto.randomUUID(), sku, libelle: lib, exception:false };
    });
    setRows(rs=> [...rs, ...additions]);
  }
  function removeRow(id){ setRows(rs=> rs.filter(r=> r.id!==id)); }
  function clearAll(){ if(confirm("Effacer toutes les références ?")) setRows([]); }
  function exportCSV(){ const csv = toCSV(effectiveRows); const fname = `referencement_${(fournisseur.name||"fournisseur").replace(/[^a-z0-9-_]/gi,"_")}.csv`; download(fname, csv); }
  function importCSV(file){ const reader = new FileReader(); reader.onload = (e)=>{ try{ const parsed = parseCSV(e.target.result); setRows(rs=>[...rs, ...parsed]); } catch{ alert("Fichier CSV invalide"); } }; reader.readAsText(file); }

  return (
    <div className="min-h-screen bg-gray-50 text-gray-900">
      <div className="max-w-7xl mx-auto px-4 py-8">
        <header className="mb-6 flex items-center justify-between">
          <div>
            <h1 className="text-2xl font-bold">Funnel Référencement – Defaults & Exceptions</h1>
            <p className="text-gray-600">Définis des règles par défaut, ajoute des références en masse, puis ne gère que les exceptions.</p>
          </div>
          <div className="flex items-center gap-2">
            <Button variant="ghost" onClick={()=> setStep(s=> Math.max(1, s-1))}><ChevronLeft className="w-4 h-4"/> Étape précédente</Button>
            <Button onClick={()=> setStep(s=> Math.min(4, s+1))}>Étape suivante <ChevronRight className="w-4 h-4"/></Button>
          </div>
        </header>

        <div className="grid grid-cols-1 md:grid-cols-4 gap-3 mb-6">
          {[
            { n:1, label:"Règles par défaut", icon: Settings2 },
            { n:2, label:"Ajout des références", icon: Plus },
            { n:3, label:"Exceptions & contrôle", icon: Factory },
            { n:4, label:"Export CSV", icon: FileSpreadsheet },
          ].map(({n,label,icon:Icon})=> (
            <div key={n} className={`rounded-2xl p-3 border ${step===n? 'bg-black text-white':'bg-white'}`}>
              <div className="flex items-center gap-2"><Icon className="w-4 h-4"/><div className="text-sm font-medium">Étape {n}</div></div>
              <div className="text-xs opacity-75 mt-1">{label}</div>
            </div>
          ))}
        </div>

        <Section title={<span className="flex items-center gap-2"><Package className="w-5 h-5"/>Fournisseur</span>}>
          <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
            <div>
              <Label>Nom du fournisseur</Label>
              <Input value={fournisseur.name} onChange={e=> setFournisseur({ ...fournisseur, name: e.target.value })} placeholder="ex: Mare Nostrum Foods"/>
            </div>
            <div>
              <Label>Contact</Label>
              <Input value={fournisseur.contact} onChange={e=> setFournisseur({ ...fournisseur, contact: e.target.value })} placeholder="ex: Laura Martinez"/>
            </div>
            <div>
              <Label>Email</Label>
              <Input type="email" value={fournisseur.email} onChange={e=> setFournisseur({ ...fournisseur, email: e.target.value })} placeholder="ex: sales@fournisseur.com"/>
            </div>
          </div>
        </Section>

        {step===1 && (
          <Section
            title={<span className="flex items-center gap-2"><Settings2 className="w-5 h-5"/>Règles par défaut (appliquées à toutes les références sauf exceptions)</span>}
            right={<div className="flex items-center gap-2"><Tag>Héritage automatique</Tag><Button variant="subtle" onClick={()=> setDefaults({...emptyRules})}><RefreshCcw className="w-4 h-4"/>Réinitialiser</Button></div>}
          >
            <div className="grid grid-cols-1 md:grid-cols-5 gap-4">
              <div><Label>Conditionnement</Label><Input value={defaults.conditionnement} onChange={e=> setDefaults({ ...defaults, conditionnement: e.target.value })} placeholder="ex: carton 10 kg"/></div>
              <div><Label>Origine</Label><Input value={defaults.origine} onChange={e=> setDefaults({ ...defaults, origine: e.target.value })} placeholder="ex: Espagne"/></div>
              <div><Label>Préparation</Label><Input value={defaults.preparation} onChange={e=> setDefaults({ ...defaults, preparation: e.target.value })} placeholder="ex: surgelé"/></div>
              <div><Label>Cuisson</Label><Input value={defaults.cuisson} onChange={e=> setDefaults({ ...defaults, cuisson: e.target.value })} placeholder="ex: prêt à cuire"/></div>
              <div><Label>Découpe</Label><Input value={defaults.decoupe} onChange={e=> setDefaults({ ...defaults, decoupe: e.target.value })} placeholder="ex: filets 120–140 g"/></div>
            </div>
            <p className="text-xs text-gray-500 mt-3">Astuce : fixe ici les valeurs communes (90% des cas). Tu ne géreras ensuite que les 10% d'exceptions.</p>
          </Section>
        )}

        {step===2 && (
          <Section
            title={<span className="flex items-center gap-2"><Plus className="w-5 h-5"/>Ajout des références (en masse ou à l'unité)</span>}
            right={<div className="flex items-center gap-2">
              <Button variant="ghost" onClick={()=> fileInputRef.current?.click()}><Upload className="w-4 h-4"/>Importer CSV</Button>
              <input ref={fileInputRef} type="file" accept=".csv" className="hidden" onChange={e=> e.target.files?.[0] && importCSV(e.target.files[0])} />
              <Button onClick={addEmptyRow}><Plus className="w-4 h-4"/>Ajouter une ligne</Button>
            </div>}
          >
            <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
              <div className="bg-gray-50 border border-gray-200 rounded-xl p-4">
                <Label>Coller ici vos références (1 par ligne). Format accepté : <span className="font-mono">SKU;Libellé</span> ou <span className="font-mono">SKU | Libellé</span> ou juste <span className="font-mono">SKU</span>.</Label>
                <textarea className="mt-2 w-full h-40 rounded-xl border border-gray-200 p-3" placeholder={`Exemples:\nSKU123;Filets de poulet\nSKU124 | Aiguillettes\nSKU125`} onBlur={(e)=>{ if(e.target.value.trim()){ bulkAddFromTextarea(e.target.value); e.target.value=''; } }} />
                <p className="text-xs text-gray-500 mt-2">Astuce : colle une liste brute, clique ailleurs pour l'ajouter automatiquement. Tu pourras éditer ensuite.</p>
              </div>

              <div>
                <div className="flex items-center justify-between mb-2">
                  <Label>Recherche / Filtre</Label>
                  <Tag>{filtered.length} / {effectiveRows.length} réf.</Tag>
                </div>
                <Input placeholder="Rechercher par SKU, libellé ou origine" value={query} onChange={e=> setQuery(e.target.value)} />
                <div className="mt-3 max-h-80 overflow-auto border border-gray-200 rounded-xl">
                  <table className="w-full text-sm">
                    <thead className="sticky top-0 bg-gray-100">
                      <tr>
                        <th className="p-2 text-left">Exception</th>
                        <th className="p-2 text-left">SKU</th>
                        <th className="p-2 text-left">Libellé</th>
                        <th className="p-2 text-left">Conditionnement</th>
                        <th className="p-2 text-left">Origine</th>
                        <th className="p-2 text-left">Préparation</th>
                        <th className="p-2 text-left">Cuisson</th>
                        <th className="p-2 text-left">Découpe</th>
                        <th className="p-2 text-left">Actions</th>
                      </tr>
                    </thead>
                    <tbody>
                      {filtered.map(r=> (
                        <tr key={r.id} className="border-t">
                          <td className="p-2 align-top"><input type="checkbox" checked={r.exception} onChange={e=> setRows(rs=> rs.map(x=> x.id===r.id? {...x, exception:e.target.checked}: x))}/></td>
                          <td className="p-2 align-top min-w-[120px]"><Input value={r.sku} onChange={e=> setRows(rs=> rs.map(x=> x.id===r.id? {...x, sku:e.target.value}: x))}/></td>
                          <td className="p-2 align-top min-w-[180px]"><Input value={r.libelle||''} onChange={e=> setRows(rs=> rs.map(x=> x.id===r.id? {...x, libelle:e.target.value}: x))}/></td>
                          {['conditionnement','origine','preparation','cuisson','decoupe'].map(field=>{
                            const placeholder = defaults[field] ? `hérite: ${defaults[field]}` : '—';
                            const val = r[field] ?? '';
                            const disabled = !r.exception;
                            return (
                              <td key={field} className="p-2 align-top min-w-[160px]">
                                <Input placeholder={disabled? placeholder: ''} disabled={disabled} value={val} onChange={e=> setRows(rs=> rs.map(x=> x.id===r.id? {...x, [field]: e.target.value}: x))}/>
                              </td>
                            );
                          })}
                          <td className="p-2 align-top"><Button variant="ghost" onClick={()=> removeRow(r.id)}><Trash2 className="w-4 h-4"/>Supprimer</Button></td>
                        </tr>
                      ))}
                      {filtered.length===0 && (<tr><td colSpan={9} className="p-4 text-center text-gray-500">Aucune référence pour ce filtre.</td></tr>)}
                    </tbody>
                  </table>
                </div>
                <div className="mt-3 flex items-center gap-2">
                  <Button variant="danger" onClick={clearAll}><Trash2 className="w-4 h-4"/>Tout effacer</Button>
                  <Button variant="subtle" onClick={addEmptyRow}><Plus className="w-4 h-4"/>Ajouter une ligne</Button>
                </div>
              </div>
            </div>
          </Section>
        )}

        {step===3 && (
          <Section title={<span className="flex items-center gap-2"><Factory className="w-5 h-5"/>Exceptions & contrôle de cohérence</span>}>
            <p className="text-sm text-gray-600 mb-3">Vérifie l'héritage : si "Exception" n'est pas coché, les colonnes affichent les valeurs effectives (défauts appliqués).</p>
            <div className="max-h-[60vh] overflow-auto border border-gray-200 rounded-xl">
              <table className="w-full text-sm">
                <thead className="sticky top-0 bg-gray-100">
                  <tr>
                    <th className="p-2 text-left">SKU</th>
                    <th className="p-2 text-left">Libellé</th>
                    <th className="p-2 text-left">Conditionnement</th>
                    <th className="p-2 text-left">Origine</th>
                    <th className="p-2 text-left">Préparation</th>
                    <th className="p-2 text-left">Cuisson</th>
                    <th className="p-2 text-left">Découpe</th>
                    <th className="p-2 text-left">Exception</th>
                  </tr>
                </thead>
                <tbody>
                  {effectiveRows.map(r=> (
                    <tr key={r.id} className="border-t">
                      <td className="p-2">{r.sku}</td>
                      <td className="p-2">{r.libelle}</td>
                      <td className="p-2">{r.conditionnement}</td>
                      <td className="p-2">{r.origine}</td>
                      <td className="p-2">{r.preparation}</td>
                      <td className="p-2">{r.cuisson}</td>
                      <td className="p-2">{r.decoupe}</td>
                      <td className="p-2">{r.exception? <Tag>Oui</Tag> : <Tag>Non</Tag>}</td>
                    </tr>
                  ))}
                  {effectiveRows.length===0 && (<tr><td colSpan={8} className="p-4 text-center text-gray-500">Ajoute des références à l'étape 2.</td></tr>)}
                </tbody>
              </table>
            </div>
          </Section>
        )}

        {step===4 && (
          <Section title={<span className="flex items-center gap-2"><FileSpreadsheet className="w-5 h-5"/>Export CSV</span>} right={<Button onClick={exportCSV}><Download className="w-4 h-4"/>Télécharger CSV</Button>}>
            <p className="text-sm text-gray-600 mb-3">Le CSV (séparateur <span className="font-mono">;</span>) contiendra les valeurs <strong>effectives</strong> (défauts appliqués sauf exceptions).</p>
            <div className="max-h-[50vh] overflow-auto border border-gray-200 rounded-xl">
              <table className="w-full text-sm">
                <thead className="sticky top-0 bg-gray-100">
                  <tr>
                    <th className="p-2 text-left">SKU</th>
                    <th className="p-2 text-left">Libellé</th>
                    <th className="p-2 text-left">Exception</th>
                    <th className="p-2 text-left">Conditionnement</th>
                    <th className="p-2 text-left">Origine</th>
                    <th className="p-2 text-left">Préparation</th>
                    <th className="p-2 text-left">Cuisson</th>
                    <th className="p-2 text-left">Découpe</th>
                  </tr>
                </thead>
                <tbody>
                  {effectiveRows.map(r=> (
                    <tr key={r.id} className="border-t">
                      <td className="p-2">{r.sku}</td>
                      <td className="p-2">{r.libelle}</td>
                      <td className="p-2">{r.exception? 'Oui':'Non'}</td>
                      <td className="p-2">{r.conditionnement}</td>
                      <td className="p-2">{r.origine}</td>
                      <td className="p-2">{r.preparation}</td>
                      <td className="p-2">{r.cuisson}</td>
                      <td className="p-2">{r.decoupe}</td>
                    </tr>
                  ))}
                </tbody>
              </table>
            </div>
            <div className="mt-3"><Button onClick={exportCSV}><Download className="w-4 h-4"/>Exporter maintenant</Button></div>
          </Section>
        )}

        <footer className="text-xs text-gray-500 mt-8">
          <p>Les données sont enregistrées localement dans votre navigateur (localStorage). Aucune donnée n'est envoyée à un serveur.</p>
        </footer>
      </div>
    </div>
  );
}
