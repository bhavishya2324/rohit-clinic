<script lang="ts">
  import { onMount } from "svelte";

  // Patient Info
  let patient = "";
  let age = "";
  let gender = "";
  let mobile = "";
  let referringDoctor = "";

  // Scan Details
  let scanType = "";
  let findings = "";
  let impression = "";

  // Charges
  let scanFee: number = 0;
  let otherCharges: number = 0;

  let invoice = "";
  let date = "";

  $: total = Number(scanFee || 0) + Number(otherCharges || 0);

  onMount(() => {
    invoice = "USG-" + Math.floor(100000 + Math.random() * 900000);
    date = new Date().toLocaleDateString("en-IN");
  });
</script>

<div class="min-h-screen bg-gradient-to-br from-indigo-100 via-slate-100 to-indigo-50 py-14">
  <div class="max-w-6xl mx-auto px-6">

    <!-- Back Button -->
    <a href="/" class="no-print text-indigo-700 font-semibold hover:underline">
      ← Back to Home
    </a>

    <!-- FORM -->
    <div class="no-print form-card mt-8">
      <h2 class="title">Ultrasound Entry</h2>

      <!-- Patient Info -->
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
          <label>Referring Doctor (Optional)</label>
          <input bind:value={referringDoctor} />
        </div>
      </div>

      <!-- Scan Details -->
      <h3 class="section-title mt-10">Scan Details</h3>

      <div class="grid md:grid-cols-2 gap-6">
        <div class="input-group">
          <label>Scan Type</label>
          <select bind:value={scanType}>
            <option value="">Select</option>
            <option>Abdomen</option>
            <option>Pelvis</option>
            <option>Obstetrics</option>
            <option>Thyroid</option>
            <option>Breast</option>
            <option>KUB</option>
          </select>
        </div>

        <div class="input-group">
          <label>Scan Fee</label>
          <input type="number" bind:value={scanFee} />
        </div>

        <div class="input-group md:col-span-2">
          <label>Findings (Optional)</label>
          <textarea rows="3" bind:value={findings}></textarea>
        </div>

        <div class="input-group md:col-span-2">
          <label>Impression (Optional)</label>
          <textarea rows="3" bind:value={impression}></textarea>
        </div>

        <div class="input-group">
          <label>Other Charges (Optional)</label>
          <input type="number" bind:value={otherCharges} />
        </div>
      </div>

      <button class="print-btn" on:click={() => window.print()}>
        Generate & Print Bill
      </button>
    </div>

    <!-- BILL -->
    <div class="bill print-only mt-14">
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

      {#if patient}<p><strong>Patient:</strong> {patient}</p>{/if}
      {#if age}<p><strong>Age:</strong> {age}</p>{/if}
      {#if gender}<p><strong>Gender:</strong> {gender}</p>{/if}
      {#if mobile}<p><strong>Mobile:</strong> {mobile}</p>{/if}
      {#if referringDoctor}
        <p><strong>Referring Doctor:</strong> {referringDoctor}</p>
      {/if}
      {#if scanType}<p><strong>Scan Type:</strong> {scanType}</p>{/if}

      {#if findings}
        <p class="mt-4"><strong>Findings:</strong> {findings}</p>
      {/if}

      {#if impression}
        <p><strong>Impression:</strong> {impression}</p>
      {/if}

      <table class="w-full mt-6">
        <tbody>
          {#if scanFee > 0}
            <tr>
              <td class="p-2">Scan Fee</td>
              <td class="p-2 text-right">₹ {scanFee}</td>
            </tr>
          {/if}

          {#if otherCharges > 0}
            <tr>
              <td class="p-2">Other Charges</td>
              <td class="p-2 text-right">₹ {otherCharges}</td>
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
  }

  .input-group {
    display: flex;
    flex-direction: column;
    gap: 6px;
  }

  input, select, textarea {
    padding: 12px;
    border-radius: 12px;
    border: 1px solid #cbd5e1;
    transition: 0.3s;
  }

  input:hover, select:hover, textarea:hover {
    border-color: #6366f1;
  }

  input:focus, select:focus, textarea:focus {
    outline: none;
    border-color: #4338ca;
    box-shadow: 0 0 0 3px rgba(67,56,202,0.2);
  }

  .print-btn {
    margin-top: 30px;
    width: 100%;
    padding: 14px;
    background: linear-gradient(135deg, #4f46e5, #312e81);
    color: white;
    border-radius: 16px;
    font-weight: 600;
    transition: 0.3s;
  }

  .print-btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 12px 24px rgba(79,70,229,0.4);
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
