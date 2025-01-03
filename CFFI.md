from curl_cffi.requests import AsyncSession

async with AsyncSession() as session:
        response = await session.get(f'{base_url}{start_url}?user_id={id}')
        data = await response.json() 
