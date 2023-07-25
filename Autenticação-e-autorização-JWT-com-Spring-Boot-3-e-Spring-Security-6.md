fonte: https://medium.com/@truongbui95/jwt-authentication-and-authorization-with-spring-boot-3-and-spring-security-6-2f90f9337421

![image](https://github.com/MichelMoraes/Jwt-Study/assets/13774108/ef0dfb7b-4545-4c43-973e-7661b67982f4)

**### Arquitetura do aplicativo**
Cenário

![image](https://github.com/MichelMoraes/Jwt-Study/assets/13774108/c8455752-e85c-470f-9d81-dc6695a01f2e)

O usuário faz uma solicitação ao serviço, buscando a criação de uma conta.
Um usuário envia uma solicitação ao serviço para autenticar sua conta.
Um usuário autenticado envia uma solicitação para acessar recursos.

![image](https://github.com/MichelMoraes/Jwt-Study/assets/13774108/2b68cffd-341d-4f6c-8a34-e9f547d6083b)


O processo de inscrição é muito simples. Um componente notável é o JwtService, um serviço personalizado utilizado para lidar com operações JWT. Mais detalhes de implementação podem ser encontrados na seção de codificação abaixo.

O processo começa quando um usuário envia uma solicitação ao serviço . Um objeto de usuário é gerado a partir dos dados da solicitação, com a senha sendo codificada usando o PasswordEncoder.
O objeto do usuário é armazenado no banco de dados usando o UserRepository, que aproveita o Spring Data JPA.
O JwtServiceé invocado para gerar um JWT para o objeto User.
O JWT é encapsulado em uma resposta JSON e posteriormente retornado ao usuário.
É importante lembrar que devemos informar ao Spring sobre o codificador de senha específico utilizado na aplicação, neste caso, estamos utilizando PasswordEncoder. Essas informações são necessárias para que o Spring autentique adequadamente os usuários, decodificando suas senhas. Vou elaborar sobre isso quando configurarmos o AuthenticationProviderna seção de codificação.


### Entrar

![image](https://github.com/MichelMoraes/Jwt-Study/assets/13774108/933796f9-ca5a-4192-a2a6-8e45ca72ec10)


O processo começa quando um usuário envia uma solicitação de login ao Serviço . Um objeto Authentication chamado UsernamePasswordAuthenticationTokené gerado, usando o nome de usuário e a senha fornecidos.

O AuthenticationManageré responsável por autenticar o objeto Authentication, tratando de todas as tarefas necessárias. Se o nome de usuário ou a senha estiverem incorretos, uma exceção é lançada e uma resposta com status HTTP 403 é retornada ao usuário.

Após a autenticação bem-sucedida, é feita uma tentativa de recuperar o usuário do banco de dados. Se o usuário não existir no banco de dados, uma resposta com status HTTP 403 será enviada ao usuário. Porém, como já passamos da etapa 2 (autenticação), esta etapa não é crucial, pois o usuário já deve estar no banco de dados.

Assim que tivermos as informações do usuário, chamamos o JwtServicepara gerar o JWT.


O JWT é então encapsulado em uma resposta JSON e retornado ao usuário.



Dois novos conceitos são introduzidos nesse processo, e darei uma breve explicação para cada um.
1. [UsernamePasswordAuthenticationToken](https://docs.spring.io/spring-security/site/docs/4.0.x/apidocs/org/springframework/security/authentication/UsernamePasswordAuthenticationToken.html) : Um tipo de objeto Authentication que pode ser criado a partir de um nome de usuário e senha enviados.
2. [AuthenticationManager](https://docs.spring.io/spring-security/site/docs/current/api/org/springframework/security/authentication/AuthenticationManager.html) : Processa o objeto de autenticação e fará todos os trabalhos de autenticação para nós.



### Acesso a Recursos


![image](https://github.com/MichelMoraes/Jwt-Study/assets/13774108/9a7a5e0e-90bc-49f0-8a5f-17020099e4bd)


Este processo é protegido pelo Spring Security. Vamos examinar seu fluxo da seguinte maneira.

O processo começa quando o usuário envia uma solicitação ao Serviço. A solicitação é primeiro interceptada por JwtAuthenticationFilter, que é um filtro personalizado integrado ao SecurityFilterChain.

Como a API é protegida, se o JWT estiver ausente, uma resposta com status HTTP 403 será enviada ao usuário.

Quando um JWT existente é recebido ,JwtService é chamado para extrair o userEmail do JWT. Se o userEmail não puder ser extraído, uma resposta com status HTTP 403 será enviada ao usuário.

Se o userEmail puder ser extraído, ele será usado para consultar as informações de autenticação e autorização do usuário via UserDetailsService.

Se as informações de autenticação e autorização do usuário não existirem no banco de dados, uma resposta com status HTTP 403 será enviada ao usuário.

Se o JWT expirar, uma resposta com status HTTP 403 será enviada ao usuário.

Após a autenticação bem-sucedida, os detalhes do usuário são encapsulados em um UsernamePasswordAuthenticationTokenobjeto e armazenados no arquivo SecurityContextHolder.

O processo de autorização do Spring Security é invocado automaticamente.

A solicitação é enviada ao controlador e uma resposta JSON bem-sucedida é retornada ao usuário.


Este processo é um pouco mais complicado, envolve alguns novos conceitos. Vamos abordá-los com mais detalhes:

1. [SecurityFilterChain](https://docs.spring.io/spring-security/site/docs/current/api/org/springframework/security/web/SecurityFilterChain.html) : uma cadeia de filtro que pode ser comparada com um HttpServletRequest. a fim de decidir se se aplica a esse pedido.
2. [SecurityContextHolder](https://docs.spring.io/spring-security/reference/servlet/authentication/architecture.html#servlet-authentication-securitycontextholder) : é onde o Spring Security armazena os detalhes de quem é [autenticado](https://docs.spring.io/spring-security/reference/features/authentication/index.html#authentication) . O Spring Security usa essas informações para autorização.
3. [UserDetailsService](https://docs.spring.io/spring-security/reference/servlet/authentication/passwords/user-details-service.html) : Serviço para buscar dados específicos do usuário.
4. [Arquitetura de Autorização](https://docs.spring.io/spring-security/reference/servlet/authorization/index.html)


### Demonstração do código-fonte

Para algumas das partes mais complicadas, fornecerei explicações detalhadas e links de referência. No entanto, para as partes restantes, você pode encontrar as informações relevantes no GitHub.

Crie o Demo Service como um projeto Spring Boot com as dependências fornecidas abaixo do arquivo POM . Eu o nomeei como segurança .

https://github.com/buingoctruong/springboot3-springsecurity6-jwt/blob/master/pom.xml



### Configuração do banco de dados


H2 é um banco de dados em memória bem conhecido e uma boa escolha quando queremos realizar uma prova de conceito rápida. O Spring Boot fornece uma interação útil com o H2, não precisamos fazer algo como instalar banco de dados, configurar esquema, configurar tabelas, preencher dados, etc. 😎

Para conectar ao banco de dados H2, precisamos adicionar as propriedades correspondentes ao arquivo application.yaml . ( Explicações detalhadas sobre as propriedades estão incluídas como comentários )

`spring: 
  jpa: 
    # Fornece a plataforma de banco de dados que está sendo usada 
    database-platform:  org.hibernate.dialect.H2Dialect 
    hibernate: 
      # Novo banco de dados é criado quando o aplicativo inicia e é destruído quando o aplicativo para 
      ddl-auto:  create-drop 
    # Mostra sql quando os dados do spring jpa executa a consulta 
    show-sql:  true 
    properties: 
      hibernate : 
        # Format queries 
        format_sql:  true 
  datasource: 
    # URL connection to database (spring-security é o nome do banco de dados) 
    url:  jdbc:h2:mem :spring-security 
    # Dependência do driver H2 SQL driver 
    -class-name:  org.h2.Driver 
    username:  root 
    password: 12345`


Arquivo application.yaml completo : https://github.com/buingoctruong/springboot3-springsecurity6-jwt/blob/master/src/main/resources/application.yaml

Entidade do usuário
Autenticação e Autorização significa coisas relacionadas ao Usuário . Vamos criar nossa classe User ( devemos manter o modelo User simples para esta demonstração, mas o modelo User do mundo real pode ser complexo )

`public enum Role {
    USER,
    ADMIN
}`


`@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
@Entity
@Table(name = "_user")
public class User implements UserDetails {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Integer id;
    private String firstName;
    private String lastName;
    private String email;
    private String password;
    @Enumerated(EnumType.STRING)
    private Role role;
    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        return List.of(new SimpleGrantedAuthority(role.name()));
    }

    @Override
    public String getUsername() {
        // email in our case
        return email;
    }

    @Override
    public boolean isAccountNonExpired() {
        return true;
    }

    @Override
    public boolean isAccountNonLocked() {
        return true;
    }

    @Override
    public boolean isCredentialsNonExpired() {
        return true;
    }

    @Override
    public boolean isEnabled() {
        return true;
    }
}`


Ao utilizar o Spring Security para autenticação e autorização em nosso aplicativo, os dados específicos do usuário devem ser fornecidos à API do Spring Security e usados ​​durante o processo de autenticação. Esses dados específicos do usuário são encapsulados no UserDetailsobjeto. UserDetailsé uma interface que inclui vários métodos. Para simplificar a integração com o Spring Security, estou implementando UserDetailsa interface, conforme demonstrado no trecho de código acima. ( Para uma explicação mais detalhada, consulte a seção de configuração de segurança ).

Explore informações adicionais sobre UserDetails neste link de referência: [UserDetails](https://docs.spring.io/spring-security/site/docs/current/api/org/springframework/security/core/userdetails/UserDetails.html)




Repositório do usuário
https://github.com/buingoctruong/springboot3-springsecurity6-jwt/blob/master/src/main/java/com/truongbn/security/repository/UserRepository.java



### User Service


`public interface UserService {
    UserDetailsService userDetailsService();
}
@Service
@RequiredArgsConstructor
public class UserServiceImpl implements UserService {
    private final UserRepository userRepository;
    @Override
    public UserDetailsService userDetailsService() {
        return new UserDetailsService() {
            @Override
            public UserDetails loadUserByUsername(String username) {
                return userRepository.findByEmail(username)
                        .orElseThrow(() -> new UsernameNotFoundException("User not found"));
            }
        };
    }
}`


UserDetailsServiceé uma interface que recupera as informações de autenticação e autorização do usuário. Possui apenas um método loadUserByUsername(), que pode ser implementado para fornecer informações do usuário para a API Spring Security. O DaoAuthenticationProviderutiliza este método para carregar as informações do usuário ao realizar o processo de autenticação.



### Serviço JWT


`public interface JwtService {
    String extractUserName(String token);

    String generateToken(UserDetails userDetails);

    boolean isTokenValid(String token, UserDetails userDetails);
}
@Service
public class JwtServiceImpl implements JwtService {
    @Value("${token.signing.key}")
    private String jwtSigningKey;
    @Override
    public String extractUserName(String token) {
        return extractClaim(token, Claims::getSubject);
    }

    @Override
    public String generateToken(UserDetails userDetails) {
        return generateToken(new HashMap<>(), userDetails);
    }

    @Override
    public boolean isTokenValid(String token, UserDetails userDetails) {
        final String userName = extractUserName(token);
        return (userName.equals(userDetails.getUsername())) && !isTokenExpired(token);
    }

    private <T> T extractClaim(String token, Function<Claims, T> claimsResolvers) {
        final Claims claims = extractAllClaims(token);
        return claimsResolvers.apply(claims);
    }

    private String generateToken(Map<String, Object> extraClaims, UserDetails userDetails) {
        return Jwts.builder().setClaims(extraClaims).setSubject(userDetails.getUsername())
                .setIssuedAt(new Date(System.currentTimeMillis()))
                .setExpiration(new Date(System.currentTimeMillis() + 1000 * 60 * 24))
                .signWith(getSigningKey(), SignatureAlgorithm.HS256).compact();
    }

    private boolean isTokenExpired(String token) {
        return extractExpiration(token).before(new Date());
    }

    private Date extractExpiration(String token) {
        return extractClaim(token, Claims::getExpiration);
    }

    private Claims extractAllClaims(String token) {
        return Jwts.parserBuilder().setSigningKey(getSigningKey()).build().parseClaimsJws(token)
                .getBody();
    }

    private Key getSigningKey() {
        byte[] keyBytes = Decoders.BASE64.decode(jwtSigningKey);
        return Keys.hmacShaKeyFor(keyBytes);
    }
}`


Para aqueles que não estão familiarizados com o JWT (JSON Web Token), você pode consultar este link para saber mais sobre ele: [JSON Web Token](https://supertokens.com/blog/what-is-jwt) .


### serviço de autenticação


`public interface AuthenticationService {
    JwtAuthenticationResponse signup(SignUpRequest request);

    JwtAuthenticationResponse signin(SigninRequest request);
}`


`@Service
@RequiredArgsConstructor
public class AuthenticationServiceImpl implements AuthenticationService {
    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;
    private final JwtService jwtService;
    private final AuthenticationManager authenticationManager;
    @Override
    public JwtAuthenticationResponse signup(SignUpRequest request) {
        var user = User.builder().firstName(request.getFirstName()).lastName(request.getLastName())
                .email(request.getEmail()).password(passwordEncoder.encode(request.getPassword()))
                .role(Role.USER).build();
        userRepository.save(user);
        var jwt = jwtService.generateToken(user);
        return JwtAuthenticationResponse.builder().token(jwt).build();
    }

    @Override
    public JwtAuthenticationResponse signin(SigninRequest request) {
        authenticationManager.authenticate(
                new UsernamePasswordAuthenticationToken(request.getEmail(), request.getPassword()));
        var user = userRepository.findByEmail(request.getEmail())
                .orElseThrow(() -> new IllegalArgumentException("Invalid email or password"));
        var jwt = jwtService.generateToken(user);
        return JwtAuthenticationResponse.builder().token(jwt).build();
    }
}`


Para obter mais detalhes sobre os processos de Sign Upe Sign In, consulte os diagramas fornecidos na seção Arquitetura do aplicativo acima.



### Filtro customizado


`@Component
@RequiredArgsConstructor
public class JwtAuthenticationFilter extends OncePerRequestFilter {
    private final JwtService jwtService;
    private final UserService userService;
    @Override
    protected void doFilterInternal(@NonNull HttpServletRequest request,
            @NonNull HttpServletResponse response, @NonNull FilterChain filterChain)
            throws ServletException, IOException {
        final String authHeader = request.getHeader("Authorization");
        final String jwt;
        final String userEmail;
        if (StringUtils.isEmpty(authHeader) || !StringUtils.startsWith(authHeader, "Bearer ")) {
            filterChain.doFilter(request, response);
            return;
        }
        jwt = authHeader.substring(7);
        userEmail = jwtService.extractUserName(jwt);
        if (StringUtils.isNotEmpty(userEmail)
                && SecurityContextHolder.getContext().getAuthentication() == null) {
            UserDetails userDetails = userService.userDetailsService()
                    .loadUserByUsername(userEmail);
            if (jwtService.isTokenValid(jwt, userDetails)) {
                SecurityContext context = SecurityContextHolder.createEmptyContext();
                UsernamePasswordAuthenticationToken authToken = new UsernamePasswordAuthenticationToken(
                        userDetails, null, userDetails.getAuthorities());
                authToken.setDetails(new WebAuthenticationDetailsSource().buildDetails(request));
                context.setAuthentication(authToken);
                SecurityContextHolder.setContext(context);
            }
        }
        filterChain.doFilter(request, response);
    }
}`

O filtro personalizado se estende OncePerRequestFilterpara garantir que nosso filtro seja invocado apenas uma vez para cada solicitação. Ele define as seguintes funcionalidades:

Recupere o userEmail analisando o Bearer Token e, posteriormente, procure as informações do usuário correspondentes no banco de dados.
Verifique a autenticidade do JWT.
Gere um objeto Authentication usando o nome de usuário e a senha fornecidos e, posteriormente, armazene-os no arquivo SecurityContextHolder.
Consulte este link para obter informações detalhadas sobre OncePerRequestFilter: [OncePerRequestFilter](https://www.google.com/search?q=OncePerRequestFilter&oq=OncePerRequestFilter&aqs=chrome..69i57j69i59l2j0i512l4j69i60.669j0j4&sourceid=chrome&ie=UTF-8)


### Configuração de segurança da Web

`@Configuration
@EnableWebSecurity
@RequiredArgsConstructor
public class SecurityConfiguration {
    private final JwtAuthenticationFilter jwtAuthenticationFilter;
    private final UserService userService;
    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http.csrf(AbstractHttpConfigurer::disable)
                .authorizeHttpRequests(request -> request.requestMatchers("/api/v1/auth/**")
                        .permitAll().anyRequest().authenticated())
                .sessionManagement(manager -> manager.sessionCreationPolicy(STATELESS))
                .authenticationProvider(authenticationProvider()).addFilterBefore(
                        jwtAuthenticationFilter, UsernamePasswordAuthenticationFilter.class);
        return http.build();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Bean
    public AuthenticationProvider authenticationProvider() {
        DaoAuthenticationProvider authProvider = new DaoAuthenticationProvider();
        authProvider.setUserDetailsService(userService.userDetailsService());
        authProvider.setPasswordEncoder(passwordEncoder());
        return authProvider;
    }

    @Bean
    public AuthenticationManager authenticationManager(AuthenticationConfiguration config)
            throws Exception {
        return config.getAuthenticationManager();
    }
}`


A @EnableWebSecurityanotação habilita a segurança da Web do Spring e configura os seguintes aspectos:

Definindo o bean authenticationProvidereste é usado durante o processo de autenticação.
Definir o bean passwordEncoderspring usará ao decodificar senhas.
Definindo o bean gerenciador de autenticação.
Definindo o bean de cadeia de filtro de segurança. Configure algumas regras como
- Enquanto lista solicitações { /api/v1/auth/**}, qualquer outra solicitação deve ser autenticada.
- Gerenciamento sem estado, o que significa que não devemos armazenar o estado de autenticação.
- Adicionar um tipo de provedor de objeto de acesso a dados - DaoAuthenticationProviderque é responsável por buscar informações do usuário e codificar/decodificar senhas.
Adicione JwtAuthenticationFilterantes UsernamePasswordAuthenticationFilterporque extraímos o nome de usuário e a senha e os atualizamos SecurityContextHolderparaJwtAuthenticationFilter
Dois novos conceitos são introduzidos aqui. Para obter mais informações, consulte os links de referência fornecidos: [DaoAuthenticationProvider](https://docs.spring.io/spring-security/site/docs/current/api/org/springframework/security/authentication/dao/DaoAuthenticationProvider.html) , [Usernamepasswordauthenticationfilter](https://docs.spring.io/spring-security/site/docs/current/api/org/springframework/security/web/authentication/UsernamePasswordAuthenticationFilter.html)



### Controlador

https://github.com/buingoctruong/springboot3-springsecurity6-jwt/blob/master/src/main/java/com/truongbn/security/controller/AuthenticationController.java

https://github.com/buingoctruong/springboot3-springsecurity6-jwt/blob/master/src/main/java/com/truongbn/security/controller/AuthorizationController.java

### Hora de testar o que fizemos

Execute o aplicativo (ele deve ser executado no 8080) e abra o Postman.

Acesse a seguinte API: http://localhost:8080/api/v1/auth/signup . Lembre-se de incluir o corpo da solicitação necessária. Depois, examine a resposta: uma mensagem de registro bem-sucedida junto com o token do usuário será retornada.

![image](https://github.com/MichelMoraes/Jwt-Study/assets/13774108/d6af5c9d-91aa-4acf-b542-580efc14b55b)


Acesse o URL da API de login: http://localhost:8080/api/v1/auth/signin , garantindo que o corpo da solicitação contenha uma senha inválida. Posteriormente, examine a resposta: o processo de autenticação falhará e o código de status HTTP será 403.

![image](https://github.com/MichelMoraes/Jwt-Study/assets/13774108/b1900865-b7a6-4d49-bdd7-199670921c3a)


Acesse o UR da API de login novamente, desta vez incluindo uma senha válida no corpo da solicitação. Prossiga para examinar a resposta: o processo de autenticação será bem-sucedido e o token do usuário será retornado.


![image](https://github.com/MichelMoraes/Jwt-Study/assets/13774108/c9720634-e977-4527-86c0-24b646a3cabc)


Acesse este http://localhost:8080/api/v1/resource sem incluir a autorização necessária. Como esta API é protegida, o recurso não pode ser acessado sem um token. Verifique a resposta para mais detalhes.

![image](https://github.com/MichelMoraes/Jwt-Study/assets/13774108/68eb1138-8dac-4320-abc8-2125e5b21200)


Copie o token do usuário gerado durante o processo de inscrição e inclua-o como um cabeçalho de autorização (tipo Bearer Token). Envie outra solicitação para a URL da API de recursos e examine a resposta: agora devemos ter acesso bem-sucedido ao recurso desejado. 😍

![image](https://github.com/MichelMoraes/Jwt-Study/assets/13774108/d3f5d9c9-6df8-4ae2-b08f-1f6d5c0d2211)



Acabamos de testemunhar uma breve demonstração do Spring Security em ação, esperamos que esteja funcionando como esperado!

O Spring Security é desafiador? Absolutamente! Pode ser bastante difícil compreender seu funcionamento interno inicialmente. Pessoalmente, mesmo depois de terminar este artigo, ainda não o entendi completamente 😆. Porém, não desista e continue perseverando 💪 . Lembre-se de que muitas pessoas estão dispostas a ajudar umas às outras, portanto, não hesite em compartilhar seus pensamentos ou preocupações na seção de comentários.

O código fonte completo pode ser encontrado neste repositório GitHub: https://github.com/buingoctruong/springboot3-springsecurity6-jwt

Feliz aprendizado!

fonte: https://medium.com/@truongbui95/jwt-authentication-and-authorization-with-spring-boot-3-and-spring-security-6-2f90f9337421

