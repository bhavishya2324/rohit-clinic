<script lang="ts">
  import { onMount } from "svelte";

  let patient = "";
  let age = "";
  let gender = "";
  let doctor = "";
  let date = "";
  let reportNo = "";

  type Test = {
    name: string;
    result: string;
    unit: string;
    normal: string;
  };

  let tests: Test[] = [
    { name: "", result: "", unit: "", normal: "" }
  ];

  let remarks = "";

  function addRow() {
    tests = [...tests, { name: "", result: "", unit: "", normal: "" }];
  }

  function removeRow(index: number) {
    tests = tests.filter((_, i) => i !== index);
  }

  onMount(() => {
    date = new Date().toLocaleDateString("en-IN");
    reportNo = "LAB-" + Math.floor(100000 + Math.random() * 900000);
  });
</script>

<div class="min-h-screen bg-gradient-to-br from-emerald-100 via-slate-100 to-emerald-50 py-14">
  <div class="max-w-6xl mx-auto px-6">

    <a href="/" class="no-print text-emerald-700 font-semibold hover:underline">
      ← Back to Home
    </a>

    <!-- FORM -->
    <div class="no-print form-card mt-8">
      <h2 class="title">Pathology Report Entry</h2>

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
      </div>

      <!-- TEST TABLE -->
      <h3 class="section-title mt-10">Tests</h3>

      <table class="w-full mt-4 border">
        <thead>
          <tr class="bg-emerald-100">
            <th>Test</th>
            <th>Result</th>
            <th>Unit</th>
            <th>Normal Range</th>
            <th></th>
          </tr>
        </thead>

        <tbody>
          {#each tests as test, i}
            <tr>
              <td><input bind:value={test.name} /></td>
              <td><input bind:value={test.result} /></td>
              <td><input bind:value={test.unit} /></td>
              <td><input bind:value={test.normal} /></td>
              <td>
                {#if tests.length > 1}
                  <button on:click={() => removeRow(i)}>✕</button>
                {/if}
              </td>
            </tr>
          {/each}
        </tbody>
      </table>

      <button class="add-btn mt-4" on:click={addRow}>
        + Add Test
      </button>

      <div class="input-group mt-6">
        <label>Remarks (Optional)</label>
        <textarea rows="3" bind:value={remarks}></textarea>
      </div>

      <button class="print-btn" on:click={() => window.print()}>
        Generate & Print Report
      </button>
    </div>

    <!-- REPORT -->
    <div class="bill print-only mt-14">
      <div class="text-center border-b pb-4 mb-6">
        <h1 class="text-2xl font-bold">
          रोहित पैथोलॉजी लैब
        </h1>
        <p>भाण्डेर (म.प्र.)</p>
      </div>

      <div class="flex justify-between text-sm mb-6">
        <div>
          {#if patient}<p><strong>Patient:</strong> {patient}</p>{/if}
          {#if age}<p><strong>Age:</strong> {age}</p>{/if}
          {#if gender}<p><strong>Gender:</strong> {gender}</p>{/if}
          {#if doctor}<p><strong>Doctor:</strong> {doctor}</p>{/if}
        </div>
        <div>
          <p><strong>Report No:</strong> {reportNo}</p>
          <p><strong>Date:</strong> {date}</p>
        </div>
      </div>

      <table class="w-full border mt-6">
        <thead>
          <tr class="bg-slate-100">
            <th>Test</th>
            <th>Result</th>
            <th>Unit</th>
            <th>Normal Range</th>
          </tr>
        </thead>

        <tbody>
          {#each tests as t}
            {#if t.name || t.result}
              <tr>
                <td>{t.name}</td>
                <td>{t.result}</td>
                <td>{t.unit}</td>
                <td>{t.normal}</td>
              </tr>
            {/if}
          {/each}
        </tbody>
      </table>

      {#if remarks}
        <p class="mt-6"><strong>Remarks:</strong> {remarks}</p>
      {/if}

      <p class="mt-10 text-right">
        <strong>Authorized Signatory</strong>
      </p>
    </div>

  </div>
</div>

<style>
  .form-card, .bill {
    background: white;
    padding: 40px;
    border-radius: 24px;
    box-shadow: 0 20px 40px rgba(0,0,0,0.1);
  }

  .title {
    font-size: 28px;
    font-weight: 700;
    text-align: center;
  }

  .section-title {
    font-size: 18px;
    font-weight: 600;
  }

  input, select, textarea {
    width: 100%;
    padding: 10px;
    border-radius: 10px;
    border: 1px solid #cbd5e1;
  }

  table input {
    border-radius: 6px;
  }

  th, td {
    padding: 10px;
    border: 1px solid #e5e7eb;
  }

  .print-btn {
    margin-top: 30px;
    width: 100%;
    padding: 14px;
    background: linear-gradient(135deg, #059669, #065f46);
    color: white;
    border-radius: 16px;
    font-weight: 600;
  }

  .add-btn {
    padding: 10px 16px;
    background: #10b981;
    color: white;
    border-radius: 10px;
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
