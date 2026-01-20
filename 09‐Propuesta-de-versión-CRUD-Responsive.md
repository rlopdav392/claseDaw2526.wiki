# **Tabla en desktop  + cards en mobile, con renderizado condicional desde React**

Pues yo cambiaría totalmente la arquitectura o disposición de los datos, no hay que mantener la misma disposición, no tiene porque seguir siendo una table, yo lo pasaría a cards:

```jsx
function useIsMobile() {
  const [isMobile, setIsMobile] = useState(window.innerWidth < 768);

  useEffect(() => {
    const handler = () => setIsMobile(window.innerWidth < 768);
    window.addEventListener('resize', handler);
    return () => window.removeEventListener('resize', handler);
  }, []);

  return isMobile;
}


const isMobile = useIsMobile();

return (
  <>
    {isMobile ? (
      <MobileProducts products={products} />
    ) : (
      <DesktopTable products={products} />
    )}
  </>
);
```