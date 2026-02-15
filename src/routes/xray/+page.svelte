<script lang="ts">
  import { onMount } from "svelte";

  let patient = "";
  let age = "";
  let gender = "";
  let doctor = "";
  let part = "";
  let view = "";
  let charges: number = 0;

  let invoice = "";
  let date = "";

  onMount(() => {
    invoice = "XR-" + Math.floor(100000 + Math.random() * 900000);
    date = new Date().toLocaleDateString("en-IN");
  });
</script>

<div class="min-h-screen bg-gradient-to-br from-slate-200 via-white to-slate-100 py-14">
  <div class="max-w-4xl mx-auto px-6">

    <a href="/" class="no-print text-slate-700 font-semibold hover:underline">
      ← Back to Home
    </a>

    <!-- FORM -->
    <div class="no-print form-card mt-8">
      <h2 class="title">X-Ray Bill Entry</h2>

      <div class="grid md:grid-cols-2 gap-6">
        <div class="input-group">
          <label>Patient Name</label>
          <input bind:value={patient} />
        </div>

        <div class="input-group">
          <label>Age</label>
          <input bind:value={age} />
        </div>

        <div class="input-group">
          <label>Gender</label>
          <select bind:value={gender}>
            <option value="">Select</option>
            <option>Male</option>
            <option>Female</option>
          </select>
        </div>

        <div class="input-group">
          <label>Ref. Doctor (Optional)</label>
          <input bind:value={doctor} />
        </div>

        <div class="input-group">
          <label>Body Part</label>
          <select bind:value={part}>
            <option value="">Select</option>
            <option>Chest</option>
            <option>Spine</option>
            <option>Skull</option>
            <option>Pelvis</option>
            <option>Hand</option>
            <option>Leg</option>
          </select>
        </div>

        <div class="input-group">
          <label>View</label>
          <select bind:value={view}>
            <option value="">Select</option>
            <option>AP</option>
            <option>PA</option>
            <option>Lateral</option>
          </select>
        </div>

        <div class="input-group md:col-span-2">
          <label>Charges</label>
          <input type="number" bind:value={charges} />
        </div>
      </div>

      <button class="print-btn" on:click={() => window.print()}>
        Generate & Print Bill
      </button>
    </div>

    <!-- BILL -->
    <div class="bill mt-14">
      <div class="text-center border-b pb-4 mb-6">
        <h1 class="text-2xl font-bold">
          रोहित एक्स-रे सेंटर
        </h1>
        <p>भाण्डेर (म.प्र.)</p>
      </div>

      <div class="flex justify-between text-sm mb-6">
        <div>
          {#if patient}<p><strong>Patient:</strong> {patient}</p>{/if}
          {#if age}<p><strong>Age:</strong> {age}</p>{/if}
          {#if gender}<p><strong>Gender:</strong> {gender}</p>{/if}
          {#if doctor}<p><strong>Doctor:</strong> {doctor}</p>{/if}
          {#if part}<p><strong>Body Part:</strong> {part}</p>{/if}
          {#if view}<p><strong>View:</strong> {view}</p>{/if}
        </div>

        <div>
          <p><strong>Invoice:</strong> {invoice}</p>
          <p><strong>Date:</strong> {date}</p>
        </div>
      </div>

      {#if charges > 0}
        <table class="w-full mt-6">
          <tbody>
            <tr class="border-t font-bold">
              <td class="p-2">X-Ray Charges</td>
              <td class="p-2 text-right">₹ {charges}</td>
            </tr>
          </tbody>
        </table>
      {/if}

      <p class="mt-12 text-right">
        <strong>Authorized Signatory</strong>
      </p>
    </div>

  </div>
</div>

<style>
  .form-card, .bill {
    background: white;
    padding: 40px;
    border-radius: 22px;
    box-shadow: 0 20px 40px rgba(0,0,0,0.1);
  }

  .title {
    font-size: 26px;
    font-weight: 700;
    text-align: center;
  }

  .input-group {
    display: flex;
    flex-direction: column;
    gap: 6px;
  }

  input, select {
    padding: 12px;
    border-radius: 12px;
    border: 1px solid #cbd5e1;
  }

  .print-btn {
    margin-top: 30px;
    width: 100%;
    padding: 14px;
    background: linear-gradient(135deg, #334155, #020617);
    color: white;
    border-radius: 16px;
    font-weight: 600;
  }

 @page {
  size: A1 portrait;
  margin: 0;
}

@media print {

  /* Remove browser default spacing */
  html, body {
    margin: 0;
    padding: 0;
  }

  /* Hide everything */
  body * {
    display: none !important;
  }

  /* Show only bill */
  .print-only,
  .print-only * {
    display: block !important;
  }

  /* Bill full page */
  .print-only {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    min-height: 100vh;
    padding: 40px;
    background: white;
  }

  /* Force-hide form no matter what */
  .no-print {
    display: none !important;
  }
}

.bill {
  page-break-inside: avoid;
  break-inside: avoid;
}

</style>
