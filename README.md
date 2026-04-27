# ProductoN1.github.io
import React, { useState, useEffect } from 'react';
import { 
  Clock, MapPin, AlertTriangle, Droplets, Flame, 
  TreePine, Wind, Activity, Leaf, Bug, X 
} from 'lucide-react';

// --- DATOS DEL ECOSISTEMA ---
const biomasData = {
  "Amazonía": {
    ubicacion: "Abarca Brasil, Perú, Colombia, Venezuela, Ecuador, Bolivia, Guyana, Surinam y Guayana Francesa.",
    descripcion: "El bosque tropical más grande del mundo, vital para la regulación climática global.",
    timeline: {
      2006: {
        salud: 85,
        estado: "Relativamente Estable",
        factores: ["Tala ilegal incipiente", "Expansión de fronteras agrícolas", "Minería a pequeña escala"],
        clima: "Precipitaciones regulares, estaciones definidas.",
        fauna: [
          { nombre: "Jaguar", estado: "Casi Amenazado" },
          { nombre: "Delfín Rosado", estado: "Vulnerable" }
        ],
        flora: [
          { nombre: "Caoba Amazónica", estado: "Vulnerable" },
          { nombre: "Castaña de Brasil", estado: "Preocupación Menor" }
        ]
      },
      2011: {
        salud: 70,
        estado: "Bajo Presión Creciente",
        factores: ["Construcción de megapresas hidroeléctricas", "Aumento de la ganadería", "Deforestación acelerada"],
        clima: "Primeras sequías anómalas registradas.",
        fauna: [
          { nombre: "Jaguar", estado: "Vulnerable" },
          { nombre: "Delfín Rosado", estado: "En Peligro" }
        ],
        flora: [
          { nombre: "Caoba Amazónica", estado: "En Peligro" },
          { nombre: "Castaña de Brasil", estado: "Vulnerable" }
        ]
      },
      2016: {
        salud: 50,
        estado: "Crisis Severa",
        factores: ["Incendios forestales masivos", "Minería de oro ilegal (Mercurio)", "Fragmentación del hábitat"],
        clima: "Sequías extremas por fenómeno de El Niño fuerte.",
        fauna: [
          { nombre: "Jaguar", estado: "En Peligro" },
          { nombre: "Delfín Rosado", estado: "En Peligro" },
          { nombre: "Águila Harpía", estado: "Vulnerable" }
        ],
        flora: [
          { nombre: "Caoba Amazónica", estado: "En Peligro Crítico" },
          { nombre: "Orquídea Cattleya", estado: "En Peligro" }
        ]
      },
      2026: {
        salud: 25,
        estado: "Punto de No Retorno (Tipping Point)",
        factores: ["Sabanaización de la selva sur", "Eventos climáticos extremos constantes", "Pérdida masiva de biodiversidad"],
        clima: "Ríos principales en mínimos históricos, temporada seca extendida.",
        fauna: [
          { nombre: "Jaguar", estado: "En Peligro Crítico" },
          { nombre: "Delfín Rosado", estado: "En Peligro Crítico" },
          { nombre: "Águila Harpía", estado: "En Peligro" }
        ],
        flora: [
          { nombre: "Caoba Amazónica", estado: "Extinción Comercial" },
          { nombre: "Castaña de Brasil", estado: "En Peligro" }
        ]
      }
    }
  },
  "Cordillera de los Andes": {
    ubicacion: "Atraviesa Venezuela, Colombia, Ecuador, Perú, Bolivia, Chile y Argentina.",
    descripcion: "La cadena montañosa más larga del mundo, hogar de glaciares tropicales y páramos únicos.",
    timeline: {
      2006: {
        salud: 80,
        estado: "Estable con advertencias",
        factores: ["Retroceso glaciar inicial", "Sobrepastoreo"],
        clima: "Temperaturas estables, nevados con buena cobertura.",
        fauna: [
          { nombre: "Oso de Anteojos", estado: "Vulnerable" },
          { nombre: "Cóndor Andino", estado: "Casi Amenazado" }
        ],
        flora: [
          { nombre: "Puya Raimondii", estado: "En Peligro" }
        ]
      },
      2011: {
        salud: 65,
        estado: "Alteración Visible",
        factores: ["Minería a tajo abierto", "Expansión urbana en laderas", "Derretimiento acelerado"],
        clima: "Aumento de temperatura local, heladas inusuales.",
        fauna: [
          { nombre: "Oso de Anteojos", estado: "Vulnerable" },
          { nombre: "Cóndor Andino", estado: "Vulnerable" }
        ],
        flora: [
          { nombre: "Puya Raimondii", estado: "En Peligro" },
          { nombre: "Árbol de la Quina", estado: "Vulnerable" }
        ]
      },
      2016: {
        salud: 45,
        estado: "Degradación del Hábitat",
        factores: ["Pérdida severa de glaciares (estrés hídrico)", "Agricultura intensiva en páramos"],
        clima: "Escasez de agua en temporada seca, clima impredecible.",
        fauna: [
          { nombre: "Oso de Anteojos", estado: "En Peligro" },
          { nombre: "Cóndor Andino", estado: "En Peligro" },
          { nombre: "Gato Andino", estado: "En Peligro" }
        ],
        flora: [
          { nombre: "Puya Raimondii", estado: "En Peligro Crítico" },
          { nombre: "Árbol de la Quina", estado: "En Peligro" }
        ]
      },
      2026: {
        salud: 30,
        estado: "Emergencia Hídrica y Ecológica",
        factores: ["Desaparición de glaciares tropicales", "Contaminación minera de cabeceras de cuenca"],
        clima: "Sequías prolongadas, pérdida del ecosistema de páramo.",
        fauna: [
          { nombre: "Oso de Anteojos", estado: "En Peligro Crítico" },
          { nombre: "Cóndor Andino", estado: "En Peligro Crítico" },
          { nombre: "Gato Andino", estado: "En Peligro Crítico" }
        ],
        flora: [
          { nombre: "Puya Raimondii", estado: "En Peligro Crítico" },
          { nombre: "Árbol de la Quina", estado: "En Peligro Crítico" }
        ]
      }
    }
  },
  "Pantanal y Cerrado": {
    ubicacion: "Principalmente en Brasil, extendiéndose a Bolivia y Paraguay.",
    descripcion: "El humedal tropical más grande del mundo y la sabana más biodiversa.",
    timeline: {
      2006: { salud: 75, estado: "Impacto Moderado", factores: ["Agricultura comercial (Soya)", "Ganadería expansiva"], clima: "Inundaciones estacionales normales.",
        fauna: [{ nombre: "Guacamayo Jacinto", estado: "En Peligro" }, { nombre: "Ciervo de los Pantanos", estado: "Vulnerable" }],
        flora: [{ nombre: "Palmera Carandá", estado: "Estable" }]
      },
      2011: { salud: 60, estado: "Pérdida de Área Sostenida", factores: ["Agroquímicos", "Deforestación para pastos"], clima: "Reducción del periodo de inundación.",
        fauna: [{ nombre: "Guacamayo Jacinto", estado: "En Peligro" }, { nombre: "Ciervo de los Pantanos", estado: "En Peligro" }],
        flora: [{ nombre: "Palmera Carandá", estado: "Vulnerable" }]
      },
      2016: { salud: 40, estado: "Crisis de Incendios", factores: ["Incendios provocados descontrolados", "Sequía histórica"], clima: "Falta de lluvias críticas, ríos secos.",
        fauna: [{ nombre: "Guacamayo Jacinto", estado: "En Peligro Crítico" }, { nombre: "Ciervo de los Pantanos", estado: "En Peligro" }],
        flora: [{ nombre: "Palmera Carandá", estado: "En Peligro" }]
      },
      2026: { salud: 20, estado: "Colapso del Ciclo del Agua", factores: ["Mega-incendios anuales", "Desecación de humedales", "Agronegocios intensivos"], clima: "Alteración permanente del ciclo de inundación.",
        fauna: [{ nombre: "Guacamayo Jacinto", estado: "En Peligro Crítico" }, { nombre: "Ciervo de los Pantanos", estado: "En Peligro Crítico" }],
        flora: [{ nombre: "Palmera Carandá", estado: "En Peligro Crítico" }]
      }
    }
  }
};

// --- BASE DE DATOS DE IMÁGENES Y DESCRIPCIONES ---
const especiesInfo = {
  "Jaguar": {
    img: "https://upload.wikimedia.org/wikipedia/commons/0/0a/Standing_jaguar.jpg",
    descripcion: "El felino más grande de América, depredador clave que regula las poblaciones de otras especies.",
    amenaza: "Pérdida y fragmentación de hábitat por deforestación, y caza furtiva."
  },
  "Delfín Rosado": {
    img: "https://upload.wikimedia.org/wikipedia/commons/9/99/Amazonas-Flussdelfin_Orinoko3.jpg",
    descripcion: "Delfín de agua dulce conocido por su inteligencia y característico color rosado.",
    amenaza: "Contaminación de ríos por mercurio (minería ilegal), caza y redes de pesca."
  },
  "Águila Harpía": {
    img: "https://upload.wikimedia.org/wikipedia/commons/c/c2/Harpia_harpyja_-captive_-upper_body-6a.jpg",
    descripcion: "Una de las aves rapaces más grandes y poderosas del mundo.",
    amenaza: "Tala de árboles gigantes donde anidan y reducción de sus presas."
  },
  "Caoba Amazónica": {
    img: "https://upload.wikimedia.org/wikipedia/commons/a/af/Swietenia_macrophylla_%2830680883066%29.jpg",
    descripcion: "Árbol imponente de madera muy valorada, refugio de múltiples especies.",
    amenaza: "Tala ilegal y sobreexplotación extrema por su madera preciosa."
  },
  "Castaña de Brasil": {
    img: "https://upload.wikimedia.org/wikipedia/commons/3/39/Bertholletia_excelsa_compose.jpg",
    descripcion: "Gigante amazónico que produce las nutritivas nueces amazónicas.",
    amenaza: "Deforestación circundante que elimina a las abejas únicas que lo polinizan."
  },
  "Orquídea Cattleya": {
    img: "https://upload.wikimedia.org/wikipedia/commons/f/f8/Cattleya_gaskelliana.jpg",
    descripcion: "Especie de flor epífita conocida mundialmente por sus colores vibrantes.",
    amenaza: "Extracción ilegal para el comercio de plantas y pérdida de bosques."
  },
  "Oso de Anteojos": {
    img: "https://upload.wikimedia.org/wikipedia/commons/0/04/2017-09-24_AT_Wien_13_Hietzing%2C_Tiergarten_Sch%C3%B6nbrunn%2C_Tremarctos_ornatus_%2832669305008%29.jpg",
    descripcion: "Único oso nativo de Sudamérica, habita en los bosques de niebla y páramos.",
    amenaza: "Avance de la frontera agrícola y cambio climático reduciendo su hábitat."
  },
  "Cóndor Andino": {
    img: "https://upload.wikimedia.org/wikipedia/commons/b/b9/AndeanCondorMale.jpg",
    descripcion: "El ave voladora más grande del mundo por su envergadura.",
    amenaza: "Envenenamiento por cebos tóxicos destinados a otros depredadores."
  },
  "Gato Andino": {
    img: "https://upload.wikimedia.org/wikipedia/commons/2/29/Gato_andino.jpg",
    descripcion: "Pequeño y esquivo felino, uno de los más amenazados de América.",
    amenaza: "Minería a tajo abierto, caza y escasez de su presa (la vizcacha)."
  },
  "Puya Raimondii": {
    img: "https://upload.wikimedia.org/wikipedia/commons/6/61/La_Puya_Raimondi.jpg",
    descripcion: "Posee la inflorescencia más grande del planeta; florece una vez y muere.",
    amenaza: "Quemas indiscriminadas de pastos y alteración climática."
  },
  "Árbol de la Quina": {
    img: "https://upload.wikimedia.org/wikipedia/commons/5/51/Quinine_plant_from_medicinal_plants_by_Robert_Bentley%2C_1880._Wellcome_L0019168.jpg",
    descripcion: "Árbol emblema andino, famoso históricamente por contener quinina.",
    amenaza: "Degradación del bosque nublado sin planes de reforestación adecuados."
  },
  "Guacamayo Jacinto": {
    img: "https://upload.wikimedia.org/wikipedia/commons/c/ce/Anodorhynchus_hyacinthinus_-Disney_-Florida-8.jpg",
    descripcion: "El loro más grande del mundo, de inconfundible plumaje azul intenso.",
    amenaza: "Tráfico ilegal de aves silvestres y destrucción de nidos por incendios."
  },
  "Ciervo de los Pantanos": {
    img: "https://upload.wikimedia.org/wikipedia/commons/8/83/Marsh_Deer%2C_Esteros_Del_Ibera%2C_Corrientes%2C_Argentina%2C_3rd._Jan._2011_-_Flickr_-_PhillipC.jpg",
    descripcion: "El cérvido sudamericano más grande, adaptado a caminar en pantanos.",
    amenaza: "Desecación de humedales por avance agrícola y sequías severas."
  },
  "Palmera Carandá": {
    img: "https://upload.wikimedia.org/wikipedia/commons/a/a1/Palmera_Caranday.jpg",
    descripcion: "Palmera robusta esencial para el refugio y alimentación de fauna.",
    amenaza: "Mega-incendios anuales que aniquilan poblaciones enteras."
  }
};

const years = [2006, 2011, 2016, 2026];

// --- COMPONENTES UI ---
const StatusBadge = ({ status }) => {
  const getColors = () => {
    if (status.includes("Crítico") || status.includes("Extinción")) return "bg-red-500/20 text-red-400 border-red-500/50";
    if (status.includes("Peligro")) return "bg-orange-500/20 text-orange-400 border-orange-500/50";
    if (status.includes("Vulnerable") || status.includes("Presión")) return "bg-yellow-500/20 text-yellow-400 border-yellow-500/50";
    return "bg-green-500/20 text-green-400 border-green-500/50";
  };
  
  return (
    <span className={`px-2 py-1 text-xs font-semibold rounded-full border ${getColors()}`}>
      {status}
    </span>
  );
};

export default function App() {
  const [selectedYear, setSelectedYear] = useState(2026);
  const [selectedBioma, setSelectedBioma] = useState("Amazonía");
  const [animatePulse, setAnimatePulse] = useState(false);
  const [zoomedImage, setZoomedImage] = useState(null); // Estado para el Modal

  const currentData = biomasData[selectedBioma].timeline[selectedYear];

  // --- Animación de cambio de año ---
  useEffect(() => {
    setAnimatePulse(true);
    const timer = setTimeout(() => setAnimatePulse(false), 500);
    return () => clearTimeout(timer);
  }, [selectedYear, selectedBioma]);

  const getHealthColor = (health) => {
    if (health > 60) return "text-green-400";
    if (health > 40) return "text-yellow-400";
    return "text-red-500";
  };

  const getHealthBarColor = (health) => {
    if (health > 60) return "bg-green-400";
    if (health > 40) return "bg-yellow-400";
    return "bg-red-500";
  };

  return (
    <div className="min-h-screen bg-slate-950 text-slate-200 font-sans selection:bg-emerald-500/30">
      
      {/* HEADER */}
      <header className="bg-slate-900 border-b border-slate-800 p-6 sticky top-0 z-50 shadow-xl">
        <div className="max-w-6xl mx-auto">
          <div className="flex flex-col md:flex-row justify-between items-center gap-4">
            <div>
              <h1 className="text-3xl font-black bg-gradient-to-r from-emerald-400 to-cyan-400 bg-clip-text text-transparent flex items-center gap-3">
                <Leaf className="text-emerald-400" />
                Cápsula del Tiempo: Biomas Suramericanos
              </h1>
              <p className="text-slate-400 text-sm mt-1">Explora el impacto ambiental de las últimas dos décadas (2006 - 2026)</p>
            </div>
            
            {/* SELECTOR DE AÑO */}
            <div className="bg-slate-950 p-2 rounded-xl border border-slate-800 flex items-center gap-2">
              <Clock className="text-slate-500 w-5 h-5 ml-2" />
              {years.map((year, index) => {
                const isSelected = selectedYear === year;
                let label = "";
                if (index === 0) label = "Hace 20 años";
                if (index === 1) label = "Hace 15 años";
                if (index === 2) label = "Hace 10 años";
                if (index === 3) label = "Actualidad";

                return (
                  <button
                    key={year}
                    onClick={() => setSelectedYear(year)}
                    className={`relative px-4 py-2 rounded-lg text-sm font-bold transition-all duration-300 ${
                      isSelected 
                        ? 'bg-emerald-500/10 text-emerald-400 ring-1 ring-emerald-500/50 shadow-[0_0_15px_rgba(16,185,129,0.2)]' 
                        : 'text-slate-500 hover:text-slate-300 hover:bg-slate-800'
                    }`}
                  >
                    <span className="block text-xs font-normal opacity-70 mb-1">{label}</span>
                    {year}
                  </button>
                );
              })}
            </div>
          </div>

          {/* SELECTOR DE BIOMA */}
          <div className="flex overflow-x-auto gap-2 mt-6 pb-2 scrollbar-hide">
            {Object.keys(biomasData).map((bioma) => (
              <button
                key={bioma}
                onClick={() => setSelectedBioma(bioma)}
                className={`whitespace-nowrap px-6 py-3 rounded-full font-medium transition-all duration-300 ${
                  selectedBioma === bioma
                    ? 'bg-slate-100 text-slate-900 shadow-lg scale-105'
                    : 'bg-slate-800 text-slate-400 hover:bg-slate-700'
                }`}
              >
                {bioma}
              </button>
            ))}
          </div>
        </div>
      </header>

      {/* CONTENIDO PRINCIPAL */}
      <main className={`max-w-6xl mx-auto p-6 transition-opacity duration-300 ${animatePulse ? 'opacity-50 scale-[0.99]' : 'opacity-100 scale-100'}`}>
        
        {/* MAPA CENTRADO */}
        <div className="w-full flex justify-center mb-10">
          <div className="relative rounded-2xl overflow-hidden border border-slate-700/50 shadow-2xl bg-slate-900 max-w-2xl w-full flex justify-center p-2">
            <img 
              src="https://i.ibb.co/LhrKmxWr/Whats-App-Image-2026-04-26-at-21-21-06-1.jpg" 
              alt="Mapa de Sudamérica" 
              className="w-full h-auto max-h-[60vh] object-contain block opacity-90 rounded-xl"
            />
          </div>
        </div>

        {/* INFORMACIÓN DEL BIOMA Y SALUD */}
        <div className="grid grid-cols-1 lg:grid-cols-3 gap-6 mb-8">
          
          <div className="lg:col-span-2 bg-slate-900 p-6 rounded-2xl border border-slate-800 relative overflow-hidden flex flex-col justify-between">
            
            <div className="absolute top-0 right-0 p-8 opacity-5 pointer-events-none">
              <MapPin className="w-48 h-48" />
            </div>

            {/* Texto del Bioma */}
            <div className="relative z-10">
              <h2 className="text-2xl font-bold text-white mb-2 flex items-center gap-2">
                <MapPin className="text-emerald-500" /> Geografía del Bioma
              </h2>
              <p className="text-slate-300 mb-4 font-medium leading-relaxed">
                {biomasData[selectedBioma].ubicacion}
              </p>
              <p className="text-slate-400 text-sm italic">
                "{biomasData[selectedBioma].descripcion}"
              </p>
            </div>

            <div className="mt-6 relative z-10 bg-slate-950/50 p-4 rounded-xl border border-slate-800/50">
              <h3 className="text-sm uppercase tracking-wider text-slate-500 font-bold mb-3 flex items-center gap-2">
                <Wind className="w-4 h-4" /> Condiciones Climáticas ({selectedYear})
              </h3>
              <p className={`font-medium ${selectedYear >= 2016 ? 'text-orange-300' : 'text-slate-300'}`}>
                {currentData.clima}
              </p>
            </div>

          </div>

          <div className="bg-slate-900 p-6 rounded-2xl border border-slate-800 flex flex-col justify-center items-center text-center">
            <Activity className={`w-12 h-12 mb-4 ${getHealthColor(currentData.salud)}`} />
            <h3 className="text-slate-400 text-sm uppercase tracking-wider font-bold mb-1">Índice de Salud Ecológica</h3>
            <div className="text-5xl font-black mb-2 flex items-baseline gap-1">
              <span className={getHealthColor(currentData.salud)}>{currentData.salud}</span>
              <span className="text-xl text-slate-600">%</span>
            </div>
            <StatusBadge status={currentData.estado} />
            
            <div className="w-full bg-slate-800 rounded-full h-3 mt-6 overflow-hidden">
              <div 
                className={`h-3 rounded-full transition-all duration-1000 ${getHealthBarColor(currentData.salud)}`}
                style={{ width: `${currentData.salud}%` }}
              ></div>
            </div>
          </div>
        </div>

        {/* FACTORES LIMITANTES */}
        <div className="mb-10">
          <h2 className="text-xl font-bold text-white mb-4 flex items-center gap-2">
            <AlertTriangle className={selectedYear >= 2016 ? 'text-red-500' : 'text-yellow-500'} /> 
            Factores Limitantes y Amenazas en {selectedYear}
          </h2>
          <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
            {currentData.factores.map((factor, idx) => (
              <div key={idx} className="bg-slate-800/50 border border-slate-700/50 p-4 rounded-xl flex items-start gap-3 backdrop-blur-sm hover:bg-slate-800 transition-colors">
                <div className={`p-2 rounded-lg ${selectedYear >= 2016 ? 'bg-red-500/10 text-red-400' : 'bg-orange-500/10 text-orange-400'}`}>
                  {factor.toLowerCase().includes('fuego') || factor.toLowerCase().includes('incendio') ? <Flame className="w-5 h-5" /> : 
                   factor.toLowerCase().includes('agua') || factor.toLowerCase().includes('sequía') || factor.toLowerCase().includes('glaciar') ? <Droplets className="w-5 h-5" /> : 
                   <AlertTriangle className="w-5 h-5" />}
                </div>
                <p className="text-sm font-medium text-slate-200 mt-1">{factor}</p>
              </div>
            ))}
          </div>
        </div>

        {/* FLORA Y FAUNA EN PELIGRO */}
        <div>
          <h2 className="text-2xl font-bold text-white mb-6 flex items-center gap-2 border-b border-slate-800 pb-4">
            <Bug className="text-emerald-500" /> Especies en Seguimiento
          </h2>
          
          <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
            
            {/* Fauna */}
            {currentData.fauna.map((animal, idx) => {
              const info = especiesInfo[animal.nombre] || { img: '', descripcion: '', amenaza: '' };
              return (
              <div 
                key={`fauna-${idx}`} 
                onClick={() => info.img && setZoomedImage({ ...info, nombre: animal.nombre })}
                className="group bg-slate-900 rounded-2xl border border-slate-800 overflow-hidden hover:border-slate-500 transition-all hover:-translate-y-2 hover:shadow-2xl hover:shadow-black/60 relative cursor-zoom-in"
              >
                <div className="h-56 bg-slate-800 relative overflow-hidden flex items-center justify-center">
                  
                  {/* Imagen */}
                  {info.img ? (
                    <img 
                      src={info.img} 
                      alt={animal.nombre} 
                      className="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110 group-hover:blur-[2px]" 
                    />
                  ) : (
                    <p className="text-slate-500 text-xs">Sin imagen</p>
                  )}

                  {/* Gradiente sutil */}
                  <div className="absolute inset-0 bg-gradient-to-t from-slate-900 via-transparent to-transparent z-10 pointer-events-none"></div>

                  {/* Degradación visual */}
                  {animal.estado.includes('Crítico') && (
                     <div className="absolute inset-0 bg-red-900/30 z-15 mix-blend-overlay animate-pulse pointer-events-none"></div>
                  )}

                  {/* OVERLAY DE INFORMACIÓN */}
                  <div className="absolute inset-0 bg-slate-950/80 p-5 flex flex-col justify-center opacity-0 group-hover:opacity-100 transition-all duration-300 z-20 translate-y-4 group-hover:translate-y-0">
                    <p className="text-slate-200 text-sm mb-3 leading-relaxed border-b border-slate-700 pb-3">
                      {info.descripcion}
                    </p>
                    <div>
                      <span className="text-red-400 text-xs font-bold uppercase tracking-wider flex items-center gap-1 mb-1">
                        <AlertTriangle className="w-3 h-3" /> Amenaza Principal:
                      </span>
                      <p className="text-slate-300 text-xs leading-relaxed line-clamp-2">
                        {info.amenaza}
                      </p>
                    </div>
                  </div>

                </div>
                <div className="p-5 relative z-20 bg-slate-900 border-t border-slate-800/50">
                  <div className="flex justify-between items-start mb-2">
                    <h3 className="font-bold text-lg text-white">{animal.nombre}</h3>
                  </div>
                  <div className="mt-2">
                    <StatusBadge status={animal.estado} />
                  </div>
                </div>
              </div>
            )})}

            {/* Flora */}
            {currentData.flora.map((planta, idx) => {
              const info = especiesInfo[planta.nombre] || { img: '', descripcion: '', amenaza: '' };
              return (
              <div 
                key={`flora-${idx}`} 
                onClick={() => info.img && setZoomedImage({ ...info, nombre: planta.nombre })}
                className="group bg-slate-900 rounded-2xl border border-slate-800 overflow-hidden hover:border-slate-500 transition-all hover:-translate-y-2 hover:shadow-2xl hover:shadow-black/60 relative cursor-zoom-in"
              >
                <div className="h-56 bg-slate-800 relative overflow-hidden flex items-center justify-center">
                  
                  {/* Imagen */}
                  {info.img ? (
                    <img 
                      src={info.img} 
                      alt={planta.nombre} 
                      className="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110 group-hover:blur-[2px]" 
                    />
                  ) : (
                    <TreePine className="w-8 h-8 text-slate-700 mx-auto opacity-50" />
                  )}

                  {/* Gradiente sutil */}
                  <div className="absolute inset-0 bg-gradient-to-t from-slate-900 via-transparent to-transparent z-10 pointer-events-none"></div>

                  {/* Degradación visual */}
                  {planta.estado.includes('Crítico') && (
                     <div className="absolute inset-0 bg-orange-900/30 z-15 mix-blend-overlay pointer-events-none"></div>
                  )}

                  {/* OVERLAY DE INFORMACIÓN */}
                  <div className="absolute inset-0 bg-slate-950/80 p-5 flex flex-col justify-center opacity-0 group-hover:opacity-100 transition-all duration-300 z-20 translate-y-4 group-hover:translate-y-0">
                    <p className="text-slate-200 text-sm mb-3 leading-relaxed border-b border-slate-700 pb-3">
                      {info.descripcion}
                    </p>
                    <div>
                      <span className="text-red-400 text-xs font-bold uppercase tracking-wider flex items-center gap-1 mb-1">
                        <AlertTriangle className="w-3 h-3" /> Amenaza Principal:
                      </span>
                      <p className="text-slate-300 text-xs leading-relaxed line-clamp-2">
                        {info.amenaza}
                      </p>
                    </div>
                  </div>

                </div>
                <div className="p-5 relative z-20 bg-slate-900 border-t border-slate-800/50">
                  <div className="flex justify-between items-start mb-2">
                    <h3 className="font-bold text-lg text-white">{planta.nombre}</h3>
                  </div>
                  <div className="mt-2">
                    <StatusBadge status={planta.estado} />
                  </div>
                </div>
              </div>
            )})}

          </div>
        </div>
      </main>

      {/* FOOTER DE ADVERTENCIA */}
      {selectedYear === 2026 && currentData.salud <= 30 && (
        <div className="fixed bottom-0 left-0 w-full bg-red-950/90 backdrop-blur-md border-t border-red-900/50 p-4 z-50 animate-in slide-in-from-bottom">
          <div className="max-w-6xl mx-auto flex items-center justify-center gap-3 text-red-200">
            <AlertTriangle className="animate-pulse text-red-500" />
            <p className="font-medium text-sm md:text-base">
              <strong>ALERTA CRÍTICA 2026:</strong> El ecosistema seleccionado se encuentra en un punto de no retorno. Las acciones de conservación inmediatas son vitales.
            </p>
          </div>
        </div>
      )}

      {/* MODAL DE IMAGEN (ZOOM) */}
      {zoomedImage && (
        <div 
          className="fixed inset-0 z-[100] flex items-center justify-center bg-black/90 p-4 backdrop-blur-sm transition-opacity duration-300 cursor-pointer"
          onClick={() => setZoomedImage(null)}
        >
          <div 
            className="relative max-w-4xl w-full flex flex-col items-center cursor-default animate-in zoom-in-95 duration-300"
            onClick={e => e.stopPropagation()}
          >
            <button 
              className="absolute -top-12 right-0 text-slate-400 hover:text-white transition-colors bg-slate-900/50 hover:bg-slate-800 rounded-full p-2"
              onClick={() => setZoomedImage(null)}
            >
              <X className="w-6 h-6" />
            </button>
            <img 
              src={zoomedImage.img} 
              alt={zoomedImage.nombre} 
              className="max-w-full max-h-[60vh] object-contain rounded-xl shadow-[0_0_40px_rgba(0,0,0,0.6)] bg-slate-900" 
            />
            <div className="bg-slate-900 w-full p-6 mt-4 rounded-xl border border-slate-700 shadow-2xl">
              <h3 className="text-2xl font-black text-white mb-2">{zoomedImage.nombre}</h3>
              <p className="text-slate-300 text-sm md:text-base leading-relaxed mb-4">{zoomedImage.descripcion}</p>
              
              <div className="bg-red-950/40 border border-red-900/50 p-4 rounded-lg flex items-start gap-3">
                <AlertTriangle className="text-red-500 shrink-0 mt-0.5" />
                <div>
                  <span className="text-red-400 text-xs font-bold uppercase tracking-wider block mb-1">Amenaza Principal:</span>
                  <p className="text-red-200 text-sm">{zoomedImage.amenaza}</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      )}

    </div>
  );
}
