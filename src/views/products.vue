<template>
  <div class="products-container">
    <h2>Lista de Productos</h2>

    <ul id="product-list">
      <li v-for="product in products" :key="product.id">
        {{ product.id }} - {{ product.name }} - ${{ product.price }}
        <button @click="confirmEdit(product)">Editar</button>
        <button @click="confirmDelete(product)">Eliminar</button>
      </li>
    </ul>

    <!-- Botón siempre visible -->
    <div class="download-section">
      <button @click="descargarPDF" class="btn-pdf">Descargar PDF</button>
    </div>
  </div>
</template>

<script>
import productApi from "../api/productApi";
import Swal from "sweetalert2";
import jsPDF from "jspdf";
import autoTable from "jspdf-autotable"; // Import correcto para Vite

export default {
  name: "Products",
  data() {
    return {
      products: [],
    };
  },
  mounted() {
    this.loadProducts();
  },
  methods: {
    async loadProducts() {
      try {
        const res = await productApi.get("/api/products");
        this.products = res.data;
      } catch (err) {
        Swal.fire("Error", "No se pudieron cargar los productos", "error");
      }
    },

    async descargarPDF() {
      const pdf = new jsPDF("p", "mm", "a4");
      const pageWidth = pdf.internal.pageSize.getWidth();
      const fechaActual = new Date().toLocaleDateString("es-ES");
      const logoUrl = "/ruta/a/tu/logo.png"; // Cambia por la ruta real

      const headerImg = new Image();
      headerImg.src = logoUrl;

      headerImg.onload = () => {
        // Logo a la izquierda
        pdf.addImage(headerImg, "PNG", 10, 10, 30, 30);

        // Título centrado
        pdf.setFontSize(18);
        pdf.setFont("helvetica", "bold");
        pdf.text("Reporte de Productos", pageWidth / 2, 20, { align: "center" });

        // Fecha a la derecha
        pdf.setFontSize(10);
        pdf.setFont("helvetica", "normal");
        pdf.text(`Fecha: ${fechaActual}`, pageWidth - 10, 20, { align: "right" });

        // Tabla de productos
        const tableColumns = ["ID", "Nombre", "Precio"];
        const tableRows = this.products.map((p) => [p.id, p.name, `$${p.price}`]);

        autoTable(pdf, {
          head: [tableColumns],
          body: tableRows,
          startY: 50,
          theme: "grid",
          headStyles: {
            fillColor: [37, 99, 235],
            textColor: 255,
            fontStyle: "bold",
            halign: "center",
          },
          bodyStyles: {
            fontSize: 11,
          },
          alternateRowStyles: {
            fillColor: [245, 245, 245],
          },
          margin: { left: 10, right: 10 },
          styles: { cellPadding: 3 },
        });

        pdf.save("productos_disponibles.pdf");
      };
    },

    confirmDelete(product) {
      Swal.fire({
        title: `¿Eliminar "${product.name}"?`,
        text: "Esta acción no se puede deshacer",
        icon: "warning",
        showCancelButton: true,
        confirmButtonText: "Sí, eliminar",
        cancelButtonText: "Cancelar",
      }).then((result) => {
        if (result.isConfirmed) {
          this.deleteProduct(product.id);
        }
      });
    },

    async deleteProduct(productId) {
      try {
        await productApi.delete(`/api/products/${productId}`);
        Swal.fire("Eliminado", "Producto eliminado correctamente", "success");
        this.loadProducts();
      } catch (err) {
        Swal.fire("Error", "No se pudo eliminar el producto", "error");
      }
    },

    confirmEdit(product) {
      Swal.fire({
        title: `¿Editar "${product.name}"?`,
        icon: "question",
        showCancelButton: true,
        confirmButtonText: "Sí, editar",
        cancelButtonText: "Cancelar",
      }).then((result) => {
        if (result.isConfirmed) {
          this.editProduct(product);
        }
      });
    },

    editProduct(product) {
      this.$router.push({ name: "EditProduct", params: { id: product.id } });
    },
  },
};
</script>

<style scoped>
.products-container {
  padding: 20px;
  font-family: Arial, sans-serif;
}

ul#product-list {
  list-style: none;
  padding: 0;
}

ul#product-list li {
  margin-bottom: 10px;
}

button {
  margin-left: 10px;
  padding: 5px 10px;
  border-radius: 5px;
  cursor: pointer;
  border: none;
}

.download-section {
  margin-top: 20px;
  text-align: center;
  display: block;
  clear: both;
}

.btn-pdf {
  background-color: #2563eb;
  color: white;
  font-weight: bold;
  padding: 10px 20px;
  border-radius: 8px;
  border: none;
  cursor: pointer;
  transition: 0.3s;
}

.btn-pdf:hover {
  background-color: #1e40af;
}
</style>
