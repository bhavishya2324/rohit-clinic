<script lang="ts">
  import { onMount } from "svelte";

  // Patient
  let patient = "";
  let age = "";
  let gender = "";
  let mobile = "";
  let address = "";

  // Visit
  let doctor = "";
  let symptoms = "";
  let diagnosis = "";

  // Charges
  let consultation: number = 0;
  let registration: number = 0;
  let other: number = 0;

  let invoice = "";
  let date = "";

  $: total =
    Number(consultation || 0) +
    Number(registration || 0) +
    Number(other || 0);

  onMount(() => {
    invoice = "OPD-" + Math.floor(100000 + Math.random() * 900000);
    date = new Date().toLocaleDateString("en-IN");
  });
</script>

<div class="min-h-screen bg-gradient-to-br from-blue-100 via-slate-100 to-blue-50 py-14">
  <div class="max-w-6xl mx-auto px-6">

    <a href="/" class="text-blue-700 font-semibold hover:underline">
      ← Back to Home
    </a>

 <!-- FORM (DO NOT PRINT) -->
<div class="form-card no-print mt-8">



      <h2 class="title">OPD Entry Form</h2>

      <!-- Patient Section -->
      <h3 class="section-title">Patient Information</h3>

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
            <option>Other</option>
          </select>
        </div>

        <div class="input-group">
          <label>Mobile (Optional)</label>
          <input bind:value={mobile} />
        </div>

        <div class="input-group md:col-span-2">
          <label>Address (Optional)</label>
          <input bind:value={address} />
        </div>
      </div>

      <!-- Visit Section -->
      <h3 class="section-title mt-10">Visit Details</h3>

      <div class="grid md:grid-cols-2 gap-6">
        <div class="input-group">
          <label>Doctor Name</label>
          <input bind:value={doctor} />
        </div>

        <div class="input-group">
          <label>Symptoms (Optional)</label>
          <input bind:value={symptoms} />
        </div>

        <div class="input-group md:col-span-2">
          <label>Diagnosis (Optional)</label>
          <input bind:value={diagnosis} />
        </div>
      </div>

      <!-- Charges -->
      <h3 class="section-title mt-10">Charges</h3>

      <div class="grid md:grid-cols-3 gap-6">
        <div class="input-group">
          <label>Consultation Fee</label>
          <input type="number" bind:value={consultation} />
        </div>

        <div class="input-group">
          <label>Registration Fee (Optional)</label>
          <input type="number" bind:value={registration} />
        </div>

        <div class="input-group">
          <label>Other Charges (Optional)</label>
          <input type="number" bind:value={other} />
        </div>
      </div>

      <button on:click={() => window.print()} class="print-btn">
        Generate & Print Bill
      </button>
    </div>

    <!-- BILL -->
    <div class="bill print-only mt-14">



  <!-- bill content here -->
      <div class="text-center border-b pb-4 mb-6">
        <h1 class="text-2xl font-bold">
          रोहित अल्ट्रासाउंड सेंटर
        </h1>
        <p>भाण्डेर (म.प्र.)</p>
      </div>

      <div class="flex justify-between text-sm mb-6">
        <div>
          <p><strong>Invoice:</strong> {invoice}</p>
          <p><strong>Date:</strong> {date}</p>
        </div>
      </div>

      <!-- Patient Info (Print Only If Filled) -->
      {#if patient}
        <p><strong>Patient:</strong> {patient}</p>
      {/if}
      {#if age}
        <p><strong>Age:</strong> {age}</p>
      {/if}
      {#if gender}
        <p><strong>Gender:</strong> {gender}</p>
      {/if}
      {#if mobile}
        <p><strong>Mobile:</strong> {mobile}</p>
      {/if}
      {#if address}
        <p><strong>Address:</strong> {address}</p>
      {/if}
      {#if doctor}
        <p><strong>Doctor:</strong> {doctor}</p>
      {/if}
      {#if symptoms}
        <p><strong>Symptoms:</strong> {symptoms}</p>
      {/if}
      {#if diagnosis}
        <p><strong>Diagnosis:</strong> {diagnosis}</p>
      {/if}

      <table class="w-full mt-6">
        <tbody>
          {#if consultation > 0}
            <tr>
              <td class="p-2">Consultation Fee</td>
              <td class="p-2 text-right">₹ {consultation}</td>
            </tr>
          {/if}

          {#if registration > 0}
            <tr>
              <td class="p-2">Registration Fee</td>
              <td class="p-2 text-right">₹ {registration}</td>
            </tr>
          {/if}

          {#if other > 0}
            <tr>
              <td class="p-2">Other Charges</td>
              <td class="p-2 text-right">₹ {other}</td>
            </tr>
          {/if}

          <tr class="font-bold border-t">
            <td class="p-2">Total</td>
            <td class="p-2 text-right">₹ {total}</td>
          </tr>
        </tbody>
      </table>

    </div>

  </div>
</div>

<style>
  .form-card {
    background: white;
    padding: 40px;
    border-radius: 24px;
    box-shadow: 0 20px 40px rgba(0,0,0,0.1);
  }

  .title {
    font-size: 28px;
    font-weight: 700;
    margin-bottom: 20px;
    text-align: center;
  }

  .section-title {
    font-weight: 600;
    font-size: 18px;
    margin-bottom: 10px;
    color: #1e293b;
  }

  .input-group {
    display: flex;
    flex-direction: column;
    gap: 6px;
  }

  input, select {
    padding: 12px 14px;
    border-radius: 12px;
    border: 1px solid #cbd5e1;
    transition: 0.25s;
  }

  input:hover, select:hover {
    border-color: #3b82f6;
  }

  input:focus, select:focus {
    outline: none;
    border-color: #2563eb;
    box-shadow: 0 0 0 3px rgba(37,99,235,0.2);
  }

  .print-btn {
    margin-top: 30px;
    width: 100%;
    padding: 14px;
    background: linear-gradient(135deg, #2563eb, #1e40af);
    color: white;
    border-radius: 16px;
    font-weight: 600;
    transition: 0.3s;
  }

  .print-btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 12px 24px rgba(37,99,235,0.4);
  }

  .bill {
    background: white;
    padding: 40px;
    border-radius: 20px;
    box-shadow: 0 20px 40px rgba(0,0,0,0.1);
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
