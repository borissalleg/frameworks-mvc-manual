# 4. Construcción y prueba de servicios

## 🎯 Objetivos de aprendizaje

- Probar manualmente endpoints REST con Postman.
- Escribir una prueba unitaria básica de un `@Service` con JUnit 5 y Mockito.
- Escribir una prueba de integración de un controlador con `@SpringBootTest`.

## 📖 Probar con Postman

Antes de automatizar pruebas, verificamos manualmente que la API responde como se espera.

!!! example "Colección Postman sugerida para TaskFlow"
    | Request | Método | URL | Body |
    |---|---|---|---|
    | Listar tareas | GET | `{{base_url}}/api/tareas` | — |
    | Crear tarea | POST | `{{base_url}}/api/tareas` | `{"title": "Estudiar Spring", "description": "Repasar DI"}` |
    | Obtener tarea | GET | `{{base_url}}/api/tareas/1` | — |
    | Actualizar tarea | PUT | `{{base_url}}/api/tareas/1` | `{"title": "Estudiar Spring Security"}` |
    | Eliminar tarea | DELETE | `{{base_url}}/api/tareas/1` | — |

    Define `base_url = http://localhost:8080` como variable de entorno en Postman para no repetirla en cada request.

!!! tip "Buena práctica"
    Verifica siempre tres cosas en cada respuesta de Postman: el **código de estado** (¿es el esperado?), el **cuerpo** (¿tiene la forma correcta?) y las **cabeceras** (por ejemplo, `Location` tras un `201 Created`).

## 🧪 Pruebas unitarias con JUnit 5 + Mockito

Una prueba unitaria de un `@Service` **no debe** levantar el contexto completo de Spring ni tocar la base de datos real — se aísla con *mocks*.

```java title="TaskServiceTest.java"
package com.taskflow.service;

import com.taskflow.dto.TaskRequest;
import com.taskflow.dto.TaskResponse;
import com.taskflow.exception.TaskNotFoundException;
import com.taskflow.model.Task;
import com.taskflow.repository.TaskRepository;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.Optional;

import static org.assertj.core.api.Assertions.assertThat;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

@ExtendWith(MockitoExtension.class)
class TaskServiceTest {

    @Mock
    private TaskRepository taskRepository;

    private TaskService taskService;

    @org.junit.jupiter.api.BeforeEach
    void setUp() {
        taskService = new TaskService(taskRepository); // inyección manual, sin contexto Spring
    }

    @Test
    void deberiaLanzarExcepcionSiLaTareaNoExiste() {
        when(taskRepository.findById(99L)).thenReturn(Optional.empty());

        assertThrows(TaskNotFoundException.class, () -> taskService.buscarPorIdDTO(99L));
    }

    @Test
    void deberiaCrearUnaTareaConLosDatosDelRequest() {
        TaskRequest request = new TaskRequest();
        request.setTitle("Escribir manual de Spring");

        when(taskRepository.save(org.mockito.ArgumentMatchers.any(Task.class)))
                .thenAnswer(inv -> inv.getArgument(0));

        TaskResponse resultado = taskService.crear(request);

        assertThat(resultado.title()).isEqualTo("Escribir manual de Spring");
        verify(taskRepository).save(org.mockito.ArgumentMatchers.any(Task.class));
    }
}
```

## 🌐 Pruebas de integración con `@SpringBootTest`

Estas sí levantan el contexto de Spring (o parte de él) y son útiles para validar que las capas funcionan **juntas**, incluyendo el mapeo HTTP:

```java title="TaskApiControllerTest.java"
package com.taskflow.controller;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.http.MediaType;
import org.springframework.test.web.servlet.MockMvc;

import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

@SpringBootTest
@AutoConfigureMockMvc
class TaskApiControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @Test
    void deberiaRechazarCreacionSinTitulo() throws Exception {
        mockMvc.perform(post("/api/tareas")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("{\"description\": \"sin título\"}"))
                .andExpect(status().isBadRequest());
    }

    @Test
    void deberiaListarTareasExitosamente() throws Exception {
        mockMvc.perform(get("/api/tareas"))
                .andExpect(status().isOk())
                .andExpect(content().contentType(MediaType.APPLICATION_JSON));
    }
}
```

| Tipo de prueba | Anotación clave | Velocidad | Qué valida |
|---|---|---|---|
| Unitaria | `@ExtendWith(MockitoExtension.class)` | Muy rápida | Lógica de un service aislado |
| Integración (web) | `@SpringBootTest` + `@AutoConfigureMockMvc` | Más lenta | Controlador + serialización + validación juntos |

!!! warning "Error común"
    Abusar de `@SpringBootTest` para **todo** hace que la suite de pruebas se vuelva lenta a medida que crece el proyecto. Reserva las pruebas de integración para flujos críticos y usa pruebas unitarias con Mockito para la mayoría de la lógica de negocio.

## ✅ Autoevaluación

- [ ] Sé construir una colección básica de Postman para probar un CRUD REST.
- [ ] Puedo escribir una prueba unitaria de un `@Service` usando Mockito.
- [ ] Entiendo la diferencia entre una prueba unitaria y una prueba de integración con `@SpringBootTest`.
