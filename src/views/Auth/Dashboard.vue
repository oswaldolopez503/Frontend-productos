<template>
  <div class="dashboard">
    <div class="dashboard-header">
      <h1>Gestión de Productos</h1>
      <button class="logout" @click="logout">Cerrar sesión</button>
    </div>

    <!-- Formulario de producto -->
    <form @submit.prevent="saveProduct" class="form-create">
      <input type="text" v-model="product.name" placeholder="Nombre del producto" :class="{ error: validationErrors.name }" />
      <input type="number" v-model="product.price" placeholder="Precio" :class="{ error: validationErrors.price }" />
      <input type="number" v-model="product.stock" placeholder="Stock" :class="{ error: validationErrors.stock }" />
      <textarea v-model="product.description" placeholder="Descripción" :class="{ error: validationErrors.description }"></textarea>
      <label class="checkbox-label">Activo: <input type="checkbox" v-model="product.is_active" /></label>

      <div class="form-buttons">
        <button type="submit">{{ editMode ? "Actualizar Producto" : "Agregar Producto" }}</button>
        <button type="button" @click="downloadPDF" class="pdf-btn">Descargar PDF</button>
      </div>
    </form>

    <!-- Tabla de productos -->
    <table>
      <thead>
        <tr>
          <th>Nombre</th><th>Descripción</th><th>Precio</th><th>Stock</th><th>Activo</th><th>Acciones</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="p in products" :key="p.id">
          <td>{{ p.name }}</td>
          <td>{{ p.description }}</td>
          <td>${{ p.price }}</td>
          <td>{{ p.stock }}</td>
          <td>{{ p.is_active ? "Sí" : "No" }}</td>
          <td>
            <button class="edit" @click="editProduct(p)">Editar</button>
            <button class="delete" @click="deleteProduct(p.id)">Eliminar</button>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script>
import { jsPDF } from "jspdf";
import autoTable from "jspdf-autotable";
import productApi from "../../api/productApi";

export default {
  name: "Dashboard",
  data() {
    return {
      products: [],
      product: { name: "", description: "", price: 0, stock: 0, is_active: true },
      editMode: false,
      editId: null,
      validationErrors: {}
    };
  },
  created() {
    this.fetchProducts();
  },
  methods: {
    async fetchProducts() {
      try {
        const response = await productApi.get("/api/products");
        this.products = response.data;
      } catch (error) {
        console.error("Error al obtener productos:", error);
      }
    },
    validate() {
      this.validationErrors = {};
      if (!this.product.name) this.validationErrors.name = true;
      if (!this.product.description) this.validationErrors.description = true;
      if (!this.product.price || this.product.price <= 0) this.validationErrors.price = true;
      if (this.product.stock < 0) this.validationErrors.stock = true;
      return Object.keys(this.validationErrors).length === 0;
    },
    async saveProduct() {
      if (!this.validate()) return;
      try {
        if (this.editMode) {
          await productApi.put(`/api/products/${this.editId}`, this.product);
          this.editMode = false;
          this.editId = null;
        } else {
          await productApi.post(`/api/products`, this.product);
        }
        this.product = { name: "", description: "", price: 0, stock: 0, is_active: true };
        this.fetchProducts();
      } catch (error) {
        console.error("Error al guardar producto:", error);
      }
    },
    editProduct(p) {
      this.product = { ...p };
      this.editMode = true;
      this.editId = p.id;
    },
    async deleteProduct(id) {
      try {
        await productApi.delete(`/api/products/${id}`);
        this.fetchProducts();
      } catch (error) {
        console.error("Error al eliminar producto:", error);
      }
    },
    logout() {
      localStorage.removeItem("token"); 
      this.$router.push("/login");      
    },
    downloadPDF() {
      const doc = new jsPDF();
      doc.text("Lista de Productos", 14, 20);

      const rows = this.products.map(p => [
        p.name,
        p.description,
        `$${p.price}`,
        p.stock,
        p.is_active ? "Sí" : "No"
      ]);

      autoTable(doc, {
        head: [["Nombre", "Descripción", "Precio", "Stock", "Activo"]],
        body: rows,
        startY: 30
      });

      doc.save("productos.pdf");
    }
  }
};
</script>

<style scoped>
.dashboard {
  max-width: 900px;
  margin: 40px auto;
  padding: 30px;
  background: #fff;
  border-radius: 12px;
  box-shadow: 0 8px 20px rgba(0,0,0,0.1);
  font-family: Arial, sans-serif;
}

.dashboard-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

button.logout {
  padding: 8px 16px;
  background-color: #ff4d4f;
  color: #fff;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-weight: bold;
}

button.logout:hover {
  background-color: #ff6666;
}

h1 {
  text-align: center;
  margin-bottom: 20px;
  color: #333;
}

.form-create {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-bottom: 20px;
}

.form-create input,
.form-create textarea {
  flex: 1 1 200px;
  padding: 10px;
  border-radius: 8px;
  border: 1px solid #ccc;
}

.form-create input.error,
.form-create textarea.error {
  border-color: #ff4d4f;
}

.checkbox-label {
  display: flex;
  align-items: center;
  gap: 5px;
  font-weight: bold;
}

.form-buttons {
  display: flex;
  gap: 10px;
  align-items: center;
  flex: 1 1 100%;
}

.form-buttons button {
  padding: 12px 20px;
  border: none;
  border-radius: 8px;
  font-weight: bold;
  cursor: pointer;
  transition: 0.3s;
}

.form-buttons button[type="submit"] {
  background-color: #4facfe;
  color: #fff;
}

.form-buttons button[type="submit"]:hover {
  background-color: #00f2fe;
}

.pdf-btn {
  background-color: #4caf50;
  color: #fff;
}

.pdf-btn:hover {
  background-color: #45a049;
}

table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 10px;
}

th, td {
  padding: 12px;
  text-align: left;
  border-bottom: 1px solid #eee;
}

th {
  background-color: #f4f6f8;
}

button.edit {
  background-color: #ff9900;
  color: #fff;
  padding: 5px 10px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  margin-right: 5px;
}

button.edit:hover {
  background-color: #ffaa33;
}

button.delete {
  background-color: #ff4d4f;
  color: #fff;
  padding: 5px 10px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}

button.delete:hover {
  background-color: #ff6666;
}
</style>

