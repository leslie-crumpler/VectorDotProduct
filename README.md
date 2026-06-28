import json

def lambda_handler(event, context):
    """
    Vector Dot Product Lambda Function

    Inputs:
        vectorA = [a1,a2,a3]=
        vectorB = [b1,b2,b3]

    Formula:
        dot = a1*b1 + a2*b2 + a3*b3
    """

    try:
        # Retrieve vectors from the Lambda event
        vectorA = event['vectorA']
        vectorB = event['vectorB']

        # Ensure each vector contains exactly three elements
        if len(vectorA) != 3 or len(vectorB) != 3:
            raise ValueError("Both vectors must contain exactly 3 elements.")

        # Convert all vector elements to floating-point numbers
        vectorA = [float(x) for x in vectorA]
        vectorB = [float(x) for x in vectorB]

    # Handle missing vector inputs
    except KeyError as e:
        return {
            'statusCode': 400,
            'body': json.dumps({
                'error': f'Missing required parameter: {str(e)}'
            })
        }

    # Handle invalid vector values
    except (ValueError, TypeError) as e:
        return {
            'statusCode': 400,
            'body': json.dumps({
                'error': str(e)
            })
        }

    # Calculate the dot product by multiplying corresponding
    # vector elements and summing the products
    dot_product = sum(a * b for a, b in zip(vectorA, vectorB))

    # Return the calculation results
    return {
        'statusCode': 200,
        'body': json.dumps({
            'function': 'Vector Dot Product',
            'vectorA': vectorA,
            'vectorB': vectorB,
            'dot_product': round(dot_product, 6)
        })
    }


# Local testing section
# This code runs only when executing the script directly
if __name__ == '__main__':

    # Three test cases for validation
    test_cases = [
        {
            'vectorA': [1, 2, 3],
            'vectorB': [4, 5, 6]
        },
        {
            'vectorA': [1, 0, 0],
            'vectorB': [0, 1, 0]
        },
        {
            'vectorA': [1.5, 2.5, 3.5],
            'vectorB': [0.5, 1.5, 2.5]
        }
    ]

    # Execute each test case and display the result
    for i, tc in enumerate(test_cases, 1):
        result = lambda_handler(tc, None)

        print(f"\nTest {i}")
        print(json.loads(result['body']))
