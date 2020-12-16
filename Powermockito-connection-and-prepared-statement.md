mockStatic(DriverManager.class);
		mockStatic(PreparedStatement.class);
		mockStatic(ResultSet.class);
		
        Connection connection = mock(Connection.class);
        PreparedStatement preparedStatement = mock(PreparedStatement.class);
        ResultSet resultSet = mock(ResultSet.class);
        
        given(connection.prepareStatement(Mockito.anyString())).willReturn(preparedStatement);
        given(preparedStatement.executeQuery()).willReturn(resultSet);
        
        Mockito.when(resultSet.next()).thenReturn(true, true, false);
        Assert.assertNotNull(impl.getData("100"));