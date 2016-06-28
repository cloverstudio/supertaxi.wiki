## General

### Success Response 
*HTTP status code is 500*

This is what /signin API returns. 


	{
		code: 1,
		time: 1467123777463,
		data: {
			token_new: 'UpQM5SM2hKyCzKoP',
			user: {
				__v: 0,
				email: 'testT61gb@test.com',
				password: '*****',
				created: 1467123777437,
				_id: '5772884116cc68e662fc072f'
			}
		}
	}

### Handled Error Response
*HTTP status code is 500*

    {
        code: 6000006, 
        time: 1467124038393 
    }