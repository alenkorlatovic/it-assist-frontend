<script setup>
import { ref, computed, onMounted } from 'vue'

const msg = ref('IT-Assist')
const naslovKvara = ref('')
const opisKvara = ref('')
const kategorijaKvara = ref('Ostalo')
const hitnostKvara = ref('Srednja')
const prijave = ref([])
async function ucitajPrijave() {
  const odgovor = await fetch('/api/prijave')
  if (odgovor.ok) {
    prijave.value = await odgovor.json()
  }
}
onMounted(async () => {
  try {
    const odgovor = await fetch('/api/auth/me')

    if (odgovor.ok) {
      prijavljeniKorisnik.value = await odgovor.json()
      await ucitajPrijave()
    } else if (odgovor.status !== 401) {
      greskaPrijave.value = 'Nije moguće provjeriti prijavu.'
    }
  } catch {
    greskaPrijave.value = 'Nije moguće povezati se sa serverom.'
  }
})
const pretraga = ref('')
const emailPrijave = ref('')
const lozinkaPrijave = ref('')
const greskaPrijave = ref('')
const prijavljeniKorisnik = ref(null)
async function odjaviSe() {
  greskaPrijave.value = ''

  try {
    const odgovor = await fetch('/api/auth/logout', { method: 'POST' })
    if (!odgovor.ok) {
      greskaPrijave.value = 'Odjava nije uspjela. Pokušaj ponovno.'
      return
    }

    prijavljeniKorisnik.value = null
    prijave.value = []
  } catch {
    greskaPrijave.value = 'Nije moguće povezati se sa serverom.'
  }
}
async function prijaviSe() {
  greskaPrijave.value = ''

  try {
    const odgovor = await fetch('/api/auth/login', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        email: emailPrijave.value,
        lozinka: lozinkaPrijave.value
      })
    })

    if (!odgovor.ok) {
      greskaPrijave.value = odgovor.status === 401
        ? 'E-mail ili lozinka nisu ispravni.'
        : 'Prijava nije uspjela. Pokušaj ponovno.'
      return
    }

    const profil = await fetch('/api/auth/me')
    if (!profil.ok) {
      greskaPrijave.value = 'Nije moguće učitati podatke o korisniku.'
      return
    }

    prijavljeniKorisnik.value = await profil.json()
    lozinkaPrijave.value = ''
    await ucitajPrijave()
  } catch {
    greskaPrijave.value = 'Nije moguće dovršiti prijavu. Provjeri radi li backend.'
  }
}
const filtriranePrijave = computed(() => {
  const pojam = pretraga.value.trim().toLowerCase()
  const rezultat = prijave.value.filter(kvar =>
    kvar.naslov.toLowerCase().includes(pojam)
  )

  if (prijavljeniKorisnik.value?.uloga !== 'tehnicar') {
    return rezultat
  }

  const redoslijedHitnosti = { Visoka: 3, Srednja: 2, Niska: 1 }

  return rezultat.sort((a, b) => {
    const aOtvorena = a.status === 'Otvorena'
    const bOtvorena = b.status === 'Otvorena'

    if (aOtvorena !== bOtvorena) return aOtvorena ? -1 : 1
    if (!aOtvorena) return 0

    return (redoslijedHitnosti[b.hitnost] ?? 0) -
           (redoslijedHitnosti[a.hitnost] ?? 0)
  })
})

async function prijaviKvar() {
 try {
  const odgovor = await fetch('/api/prijave', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      naslov: naslovKvara.value,
      opis: opisKvara.value,
      kategorija: kategorijaKvara.value,
      hitnost: hitnostKvara.value
    })
  })

  if (!odgovor.ok) {
    alert('Prijava nije spremljena. Provjeri naslov i opis.')
    return
  }

  const novaPrijava = await odgovor.json()
  prijave.value.push(novaPrijava)
} catch {
  alert('Ne mogu se povezati s backendom.')
  return
}
  naslovKvara.value = ''
opisKvara.value = ''
kategorijaKvara.value = 'Ostalo'
hitnostKvara.value = 'Srednja'
}
async function preuzmiKvar(id) {
  try {
    const odgovor = await fetch(`/api/prijave/${id}/preuzmi`, {
      method: 'PATCH'
    });

    if (!odgovor.ok) {
      const podaci = await odgovor.json().catch(() => null);
      alert(podaci?.poruka ?? 'Preuzimanje kvara nije uspjelo.');
      return;
    }

    prijave.value = prijave.value.map(kvar =>
  kvar.id === id ? { ...kvar, status: 'U radu' } : kvar
);
  } catch {
    alert('Nije moguće povezati se s poslužiteljem.');
  }
}
async function rijesiKvar(id) {
  try {
    const odgovor = await fetch(`/api/prijave/${id}/rijesi`, {
      method: 'PATCH'
    });

    if (!odgovor.ok) {
      const podaci = await odgovor.json().catch(() => null);
      alert(podaci?.poruka ?? 'Rješavanje prijave nije uspjelo.');
      return;
    }

    prijave.value = prijave.value.filter(kvar => kvar.id !== id);
  } catch {
    alert('Rješavanje prijave nije uspjelo.');
  }
}
async function zatvoriPrijavu(id) {
  try {
    const odgovor = await fetch(`/api/prijave/${id}/zatvori`, {
      method: 'PATCH'
    });

    if (!odgovor.ok) {
      const podaci = await odgovor.json().catch(() => null);
      alert(podaci?.poruka ?? 'Zatvaranje prijave nije uspjelo.');
      return;
    }

    prijave.value = prijave.value.map(kvar =>
      kvar.id === id ? { ...kvar, status: 'Zatvorena' } : kvar
    );
  } catch {
    alert('Nije moguće povezati se s poslužiteljem.');
  }
}
async function vratiPrijavuURad(id) {
  try {
    const odgovor = await fetch(`/api/prijave/${id}/vrati-u-rad`, {
      method: 'PATCH'
    });

    if (!odgovor.ok) {
      const podaci = await odgovor.json().catch(() => null);
      alert(podaci?.poruka ?? 'Vraćanje prijave u rad nije uspjelo.');
      return;
    }

    prijave.value = prijave.value.map(kvar =>
      kvar.id === id ? { ...kvar, status: 'U radu' } : kvar
    );
  } catch {
    alert('Nije moguće povezati se s poslužiteljem.');
  }
}

</script>


<template>
  <h1>{{ msg }}</h1>
 <form v-if="!prijavljeniKorisnik" @submit.prevent="prijaviSe">
  <h2>Prijava korisnika</h2>

  <p>
    <label>
      E-mail:
      <input v-model.trim="emailPrijave" type="email" autocomplete="username" required />
    </label>
  </p>

  <p>
    <label>
      Lozinka:
      <input v-model="lozinkaPrijave" type="password" autocomplete="current-password" required />
    </label>
  </p>

  <button type="submit">Prijavi se</button>
  <p v-if="greskaPrijave" role="alert">{{ greskaPrijave }}</p>
</form>
<div v-else>
  <p>Prijavljen si kao: {{ prijavljeniKorisnik.email }}</p>
  <button type="button" @click="odjaviSe">Odjavi se</button>
  <p v-if="greskaPrijave" role="alert">{{ greskaPrijave }}</p>
</div>
<section class="prijava-kartica">
  <h2>Nova prijava kvara</h2>
  <label>Naslov kvara: <input v-model="naslovKvara" /></label>
  <p>
  <label>Opis kvara: <textarea v-model="opisKvara" rows="3"></textarea></label>
</p>
<p>
  <label>Kategorija:
    <select v-model="kategorijaKvara">
      <option>Računalo</option>
      <option>Pisač</option>
      <option>Mreža</option>
      <option>Ostalo</option>
    </select>
  </label>
</p>
<p>
  <label>Hitnost:
    <select v-model="hitnostKvara">
      <option>Niska</option>
      <option>Srednja</option>
      <option>Visoka</option>
    </select>
  </label>
</p>
<button type="button" @click="prijaviKvar" :disabled="!naslovKvara.trim() || !opisKvara.trim()">
  Prijavi kvar
</button>
</section>
<h2>Prijavljeni kvarovi</h2>
<p>Prikazano: {{ filtriranePrijave.length }} od {{ prijave.length }}</p>
<p>
  <label>Traži po naslovu: <input v-model="pretraga" /></label>
  <button v-if="pretraga" type="button" @click="pretraga = ''">Očisti pretragu</button>
</p>
<p v-if="prijave.length === 0">Još nema prijavljenih kvarova.</p>
<p v-else-if="filtriranePrijave.length === 0">Nema prijava koje odgovaraju pretrazi.</p>
<ol v-else class="popis-kvarova">
  <li v-for="(kvar, indeks) in filtriranePrijave" :key="kvar.id">
    <strong>{{ kvar.naslov }}</strong> — {{ kvar.status }}<br>
    Opis: {{ kvar.opis }}
    Kategorija: {{ kvar.kategorija }}<br>
    Hitnost: {{ kvar.hitnost }}<br>
    <button
  v-if="prijavljeniKorisnik?.uloga === 'tehnicar' && kvar.status === 'Otvorena'"
  type="button"
  @click="preuzmiKvar(kvar.id)"
>
  Preuzmi
</button>
<button
  v-if="prijavljeniKorisnik?.uloga === 'tehnicar' && kvar.status === 'U radu'"
  type="button"
  @click="rijesiKvar(kvar.id)"
>
  Označi kao riješenu
</button>
<button
  v-if="prijavljeniKorisnik?.uloga === 'zaposlenik' && kvar.status === 'Riješena'"
  type="button"
  @click="zatvoriPrijavu(kvar.id)"
>
  Zatvori prijavu
</button>
<button
  v-if="prijavljeniKorisnik?.uloga === 'zaposlenik' && kvar.status === 'Riješena'"
  type="button"
  @click="vratiPrijavuURad(kvar.id)"
>
  Vrati u rad
</button>

  </li>
</ol>
</template>
<style>
body {
  margin: 0;
  background: #f1f5f9;
  color: #172033;
  font-family: system-ui, sans-serif;
}

#app {
  box-sizing: border-box;
  max-width: 1000px;
  margin: 0 auto;
  padding: 24px 16px;
}

h1 {
  color: #163c6b;
}

form, .prijava-kartica {
  padding: 20px;
  background: #fff;
  border: 1px solid #dbe3ec;
  border-radius: 12px;
}

input,
textarea,
select {
  box-sizing: border-box;
  max-width: 100%;
  padding: 8px 10px;
  border: 1px solid #aebccd;
  border-radius: 6px;
  font: inherit;
}

button {
  padding: 8px 14px;
  border: 0;
  border-radius: 6px;
  background: #1d4e89;
  color: #fff;
  font: inherit;
  cursor: pointer;
}

button:disabled {
  opacity: 0.55;
  cursor: not-allowed;
}
.prijava-kartica {
  box-sizing: border-box;
  max-width: 600px;
  margin-top: 16px;
}

.prijava-kartica h2 {
  margin-top: 0;
}

.prijava-kartica label {
  display: grid;
  gap: 6px;
}
.popis-kvarova {
  max-width: 600px;
  padding-left: 0;
  list-style-position: inside;
}

.popis-kvarova > li {
  margin-bottom: 12px;
  padding: 16px 20px;
  background: #fff;
  border: 1px solid #dbe3ec;
  border-radius: 12px;
  line-height: 1.5;
  overflow-wrap: anywhere;
}

.popis-kvarova button {
  margin-top: 8px;
}
</style>