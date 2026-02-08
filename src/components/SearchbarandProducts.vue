<template>
    <section class="Searchbarandproducts" id="SearchbarandProducts">
        <div class="Brand">
            <input type="text" v-model="busqueda" placeholder="Escribe algo..." /> 
        </div>

  <div class="products">
    <div class="product-card" v-for="producto in productos" :key="producto.id">

      <img :src="producto.imagen" alt="producto">
      <div class=card_body>
        <h2>{{ producto.nombre }}</h2>
        <p>{{ producto.descripcion }}</p>
        <p>Precio: ${{ producto.precio }}</p>
        <button>Comprar ahora</button>
      </div>

    </div>
   </div>
    </section>
</template>

<script>
export default {
  data() {
    return {
      busqueda: "",
      productos: [
        {
          nombre: "laptop",
          descripcion: "Una laptop para juegos",
          precio: 15000,
          Imagen: "https://placehold.co/200/00A86B/FFFFFF?text=Laptop",
        },
        {
          nombre: "smartphone",
          descripcion: "Un smartphone de última generación",
          precio: 8000,
          Imagen: "https://placehold.co/200/FF5733/FFFFFF?text=Smartphone",
        },
        {
          nombre: "auriculares",
          descripcion: "Auriculares con cancelación de ruido",
          precio: 2000,
          Imagen: "https://placehold.co/200/3357FF/FFFFFF?text=Auriculares",
        },
        {
          nombre: "monitor",
          descripcion: "Monitor 4K de alta resolución",
          precio: 5000,
          Imagen: "https://placehold.co/200/8D33FF/FFFFFF?text=Monitor",
        },
        {
          nombre: "zapatos",
          descripcion: "Zapatos de cuero de alta calidad",
          precio: 1500,
          Imagen: "https://placehold.co/200/00A86B/FFFFFF?text=Zapatos",
        },
        {
          nombre: "chaqueta",
          descripcion: "Chaqueta de cuero de alta calidad",
          precio: 2500,
          Imagen: "https://placehold.co/200/FF5733/FFFFFF?text=Chaqueta",
        },
        {
          nombre: "Sillón",
          descripcion: "Sillón de seda cómodo y elegante",
          precio: 2000,
          Imagen: "https://placehold.co/200/3357FF/FFFFFF?text=Sillón",
        },
        {
          nombre: "Pantalla Plana ",
          descripcion: "Enorme pantalla plana de alta definición",
          precio: 5000,
          Imagen: "https://placehold.co/200/8D33FF/FFFFFF?text=Pantalla+Plana",
        },
        {
          nombre: "Pantalón",
          descripcion: "Pantalón de algodón cómodo y duradero",
          precio: 1200,
          Imagen: "https://placehold.co/200/00A86B/FFFFFF?text=Pantalón",
        },
        {
          nombre: "Gorro",
          descripcion: "Gorro de lana cálido y perfecto para inviernos helados",
          precio: 800,
          Imagen: "https://placehold.co/200/FF5733/FFFFFF?text=Gorro",
        },
        {
          nombre: "Lámpara de Mesa",
          descripcion: "Lámpara de mesa con luz cálida y ajuste de brillo",
          precio: 2000,
          Imagen: "https://placehold.co/200/3357FF/FFFFFF?text=Lámpara+de+Mesa",
        },
        {
          nombre: "Gafas de Sol",
          descripcion: "Gafas de sol con protección UV y lentes polarizados",
          precio: 1500,
          Imagen: "https://placehold.co/200/8D33FF/FFFFFF?text=Gafas+de+Sol",
        },
        {
          nombre: "Conjunto de pulseras",
          descripcion: "Conjunto de pulseras de plata y oro",
          precio: 1200,
          Imagen: "https://placehold.co/200/8D33FF/FFFFFF?text=Conjunto+de+pulseras",
        },
        {
          nombre: "Collar de ópalos",
          descripcion: "Collar de ópalos de la mejor calidad y presentación, relucientes y únicos",
          precio: 2500,
          Imagen: "https://placehold.co/200/FF5733/FFFFFF?text=Collar+de+ópalos",
        },
        {
          nombre: "Teclado mecánico",
          descripcion: "Teclado mecánico con switches y retroiluminación RGB",
          precio: 2000,
          Imagen: "https://placehold.co/200/3357FF/FFFFFF?text=Teclado+mecánico",
        },
        {
          nombre: "Funda para laptop",
          descripcion: "Funda resistente para laptop de 15 pulgadas",
          precio: 1200,
          Imagen: "https://placehold.co/200/8D33FF/FFFFFF?text=Funda+para+laptop",
        },
        {
          nombre: "protector de pantalla",
          descripcion: "Protector de pantalla de alta calidad para laptops",
          precio: 1500,
          Imagen: "https://placehold.co/200/00A86B/FFFFFF?text=Protector+de+pantalla",
        },
        {
          nombre: "Bufanda de lana",
          descripcion: "Bufanda de lana cálida y suave para inviernos",
          precio: 800,
          Imagen: "https://placehold.co/200/FF5733/FFFFFF?text=Bufanda+de+lana",
        },
        {
          nombre: "Mochila de viaje",
          descripcion: "Mochila resistente y espaciosa para viajes",
          precio: 2000,
          Imagen: "https://placehold.co/200/3357FF/FFFFFF?text=Mochila+de+viaje",
        },
        {
          nombre: "Anillo de compromiso",
          descripcion: "Anillo de compromiso de oro y diamantes",
          precio: 5000,
          Imagen: "https://placehold.co/200/8D33FF/FFFFFF?text=Anillo+de+compromiso",
        }
      ]
    };
  },


  computed: {
    productosFiltrados() {
      return this.productos.filter(producto =>
        producto.nombre.toLowerCase().includes(this.busqueda.toLowerCase())
      );
    }
  }
};
</script>

<style>
.container {
  max-width: 1200px;
  margin: 0 auto;
}

.background {
  background-color: #f5f5f5;
  min-height: 100vh;
  padding: 20px;
}


input {
  width: 100%;
  padding: 10px;
  font-size: 16px;
  border: 1px solid #ccc;
  border-radius: 4px;
}

.products {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
  margin-top: 20px;
  columns: 4;
}

.product-card {
  background-color: #fff;
  border: 1px solid #ddd;
  border-radius: 4px;
  padding: 16px;
  width: calc(33.333% - 20px);
}

.product-card img {
  width: 100%;
  height: auto;
}

.card_body {
  padding: 10px;
}

.product-card h2 {
  font-size: 18px;
  margin: 0 0 10px;
}

</style>
