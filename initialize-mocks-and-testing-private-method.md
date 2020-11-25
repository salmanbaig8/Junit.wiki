@InjectMocks
	private RepoImpl RepoImpl;
	
	@Mock
	JdbcTemplate jdbcTemplate;
	
	@Rule
	public ExpectedException expectedException = ExpectedException.none();
	
	@Mock
    private Enum enum;
	
	@Before
	public void setUp() throws Exception {
		MockitoAnnotations.initMocks(this);
	}

 Method method = impl.class.getDeclaredMethod("methodname", List.class, object.class, Long.class, String.class);
        method.setAccessible(true);
        method.invoke(impl, paramlist, paramobj, minutes, param);
 