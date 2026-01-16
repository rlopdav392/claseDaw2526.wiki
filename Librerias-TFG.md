* **Contexto**: Context API, Redux Toolkit, Zustand
* **Fetching data**: [ React Query, SWR ] + Axios o Fetching data
* **UI iconos**: Lucide React, heroicons, ...
* **UI componentes**: ShadCN (typscript), Material UI (typescript), Chakra UI (no typscript)
* **Autenticación**: Next (Lucia, next auth, Oslo,..) React(contexto con localstorage / sesion storage)
* **Conditional styling**: CLSX, classnames
* **Forms/loader+input**: 
    - Lectura de los input con useState(controlled Form) o useRef(uncontrolled Form)
    - O uso de los loader y actions de react router dom para la lectura de los input: los loaders de por si son bloqueantes, para una mejor experiencia de la UI, los loader los podemos hacer no bloqueantes con defer + supense fallback + await
    - En Next: por defecto es bloqueante como los loader, entonces para conseguir el renderizado incremental o streaming, se usa tbe los suspense-fallback-await y ya.
* **Forms/errores**:
   - Errores durante el fetching data: Son capturados en ruta con los loader - errorElement/useRouteError
   - Errores de validación del formulario: Son capturados en componente con los actionData - useActionData
* **Forms/onChange**: useDebouncedCallback o lodash.
* **Forms/Validaciones**: zod
* **Form/en Next** => hook action state, codigo de referencia: 
      - [formulario](https://github.com/rlopdav392/claseDaw2526/blob/main/NEXT/form%20server%20action/sign-in-form2.tsx)
      - [action del form](https://github.com/rlopdav392/claseDaw2526/blob/main/NEXT/form%20server%20action/sing-in2.ts)
      - [tipado del actionstate](https://github.com/rlopdav392/claseDaw2526/blob/main/NEXT/form%20server%20action/types.ts)
* **CSS**: modules CSS, tailwind
* **Routing**: React router dom, next: Next.js App Router
* **Búsquedas/filtrado**: useSearchParam o Nuqs
* **Paginación**: Nuqs