<script setup>
import { reactive } from "vue";

const estado = reactive({
  numero1: 0,
  numero2: 0,
  operacao: "+"
});

const calcularResultado = () => {
  switch (estado.operacao) {
    case "+":
      return estado.numero1 + estado.numero2;
    case "-":
      return estado.numero1 - estado.numero2;
    case "*":
      return estado.numero1 * estado.numero2;
    case "/":
      return estado.numero2 !== 0
        ? (estado.numero1 / estado.numero2).toFixed(2)
        : "Erro";
    default:
      return 0;
  }
};
</script>

<template>
  <main class="container mt-5">
    <section class="card shadow-sm">
      <div class="card-body">

        <header class="mb-4 text-center">
          <h2 class="card-title">Calculadora Vue</h2>
        </header>

        <form class="row mb-3">
          <div class="col-md-4 mb-2">
            <input type="number" class="form-control" :value="estado.numero1"
              @input="evento => estado.numero1 = Number(evento.target.value)" placeholder="Número 1" />
          </div>

          <div class="col-md-4 mb-2">
            <select class="form-select" :value="estado.operacao" @change="evento => estado.operacao = evento.target.value">
              <option value="+">+</option>
              <option value="-">-</option>
              <option value="*">*</option>
              <option value="/">/</option>
            </select>
          </div>

          <div class="col-md-4 mb-2">
            <input type="number" class="form-control" :value="estado.numero2"
              @input="evento => estado.numero2 = Number(evento.target.value)" placeholder="Número 2" />
          </div>
        </form>

        <section class="text-center mt-4">
          <h4>Resultado</h4>
          <p class="fs-3 fw-bold">
            {{ calcularResultado() }}
          </p>
        </section>

      </div>
    </section>
  </main>
</template>

<style scoped>
.card {
  border: 2px solid #f5a3c7;
}

.card-title {
  color: #d63384;
}

.form-control:focus,
.form-select:focus {
  border-color: #f5a3c7;
  box-shadow: 0 0 0 0.2rem rgba(245, 163, 199, 0.4);
}

p {
  color: #d63384;
}
</style>
